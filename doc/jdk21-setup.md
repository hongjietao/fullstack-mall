# JDK 21 项目级隔离方案

> 目标：本项目后端使用 JDK 21 构建，同时保持机器上其他项目继续使用 JDK 8，两者互不干扰。
>
> 实施日期：2026-08-13 ｜ 平台：macOS (Apple Silicon, Darwin 25.1)

---

## 1. 背景

`backend/pom.xml` 声明了 `<java.version>21</java.version>`，父工程为 Spring Boot 3.5.16 —— Spring Boot 3.x 最低要求 JDK 17。

但实施前机器上的环境是：

- 只安装了一个 JDK：Amazon Corretto 8（`1.8.0_452`）
- `~/.zshrc` 硬编码了全局 `JAVA_HOME` 指向 Corretto 8
- Maven 3.6.3（`/opt/maven`）运行在 JDK 8 上

结果是本项目**根本无法编译**，`maven-compiler-plugin` 会直接报 `invalid target release: 21`。

同时不能简单地把全局 `JAVA_HOME` 改成 21——机器上其他项目依赖 JDK 8。因此需要一个**按目录生效**的切换机制。

---

## 2. 方案选型

| 方案 | 结论 | 理由 |
|---|---|---|
| **direnv** | ✅ **采用** | 按目录自动切换环境变量，对终端、Maven、任何 CLI 工具统一生效；不侵入现有全局配置；配置文件可随仓库走 |
| mise | 未采用 | 功能更全（能自己下载 JDK），但引入的抽象层更多，本项目只需要切 Java |
| jenv | 未采用 | 仅管 Java，需手动 `jenv add` 注册每个 JDK，向 Maven 传递 `JAVA_HOME` 偶尔需额外插件 |
| 项目内包装脚本 | 未采用 | 零依赖，但只有走该脚本才生效，直接敲 `mvn` / `java` 仍是 JDK 8，容易踩空 |
| Maven toolchains | 未采用 | 只能约束**编译器**版本；`spring-boot-maven-plugin` 本身要求 JVM ≥ 17 才能运行，单靠它解决不了问题 |

JDK 发行版选择 **Eclipse Temurin 21**（社区最主流的 OpenJDK 构建，IDEA 默认推荐）。

---

## 3. 实施步骤

### 3.1 安装 JDK 21

```bash
brew install --cask temurin@21
```

> ⚠️ 这一步会调用 `sudo installer -pkg` 把 JDK 写入 `/Library/Java/JavaVirtualMachines`，
> **必须在能交互输入密码的真实终端里执行**。在无 tty 的环境（后台任务、CI、AI 工具的非交互 shell）
> 中会失败并提示 `sudo: a terminal is required to read the password`。
>
> 若失败，下载的 pkg 已缓存在 `~/Library/Caches/Homebrew/downloads/`，
> 换到 Terminal.app 重跑会跳过下载直接进入安装。

安装后确认存在两个 JDK：

```bash
$ /usr/libexec/java_home -V
Matching Java Virtual Machines (2):
    21.0.12 (arm64) "Eclipse Adoptium" - "OpenJDK 21.0.12"  /Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
    1.8.0_452 (arm64) "Amazon" - "Amazon Corretto 8"        /Library/Java/JavaVirtualMachines/amazon-corretto-8.jdk/Contents/Home
```

### 3.2 安装 direnv 并挂载 shell hook

```bash
brew install direnv
```

在 `~/.zshrc` **末尾**追加（必须在原有 `export JAVA_HOME=...JDK8` 之后，让 direnv 在每次提示符前覆盖它）：

```bash
# direnv：按目录加载 .envrc（本项目用它切到 JDK 21）
eval "$(direnv hook zsh)"
```

改完需要**新开一个终端窗口**才生效。

> 原有的全局 `JAVA_HOME=corretto-8` 一行保持不动，其他项目行为完全不变。

### 3.3 添加 `.envrc`

在**仓库根目录**（不是 `backend/`）创建 `.envrc`。

选择放在仓库根而非 `backend/` 的原因：`JAVA_HOME` 只影响 java/maven，前端的 Node 工具链完全不受它影响；放在根目录可以让"在仓库根执行 `mvn -f backend/pom.xml`"以及 IDE / AI 工具在根目录工作时同样拿到 JDK 21。隔离效果不变。

```bash
find_jdk21() {
  local candidate
  for candidate in \
    "$(/usr/libexec/java_home -v 21 2>/dev/null)" \
    /Library/Java/JavaVirtualMachines/*/Contents/Home \
    /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
  do
    if [ -n "$candidate" ] && [ -r "$candidate/release" ] &&
       grep -q '^JAVA_VERSION="21' "$candidate/release"; then
      printf '%s' "$candidate"
      return 0
    fi
  done
  return 1
}

if JAVA_21_HOME="$(find_jdk21)"; then
  export JAVA_HOME="$JAVA_21_HOME"
  PATH_add "$JAVA_HOME/bin"
else
  log_error "未找到 JDK 21，本项目需要它。请执行：brew install --cask temurin@21"
fi

unset -f find_jdk21
```

授权（direnv 用内容哈希做授权，**每次修改 `.envrc` 后都要重新执行**）：

```bash
direnv allow
```

### 3.4 `.gitignore`

```gitignore
# direnv 本地缓存（.envrc 本身建议提交，缓存目录不提交）
.direnv/
```

### 3.5 IntelliJ IDEA 配置

**IDEA 不读 `.envrc`**，必须单独设置。以下均为 per-project 设置，不影响其他 JDK 8 项目：

| 位置 | 设置项 | 值 |
|---|---|---|
| 项目结构 (⌘;) → 项目 | SDK | `temurin-21` |
| 项目结构 → 项目 | 语言级别 | `21` |
| 项目结构 → 模块 | 各模块语言级别 | 继承项目（确认 `contract` / `service` 未被单独覆盖） |
| 设置 → 构建工具 → Maven → 运行程序 | JRE | 使用项目 SDK（Temurin 21） |
| 设置 → 构建工具 → Maven → 正在导入 | 用于导入器的 JDK | 21 |

> 「用于导入器的 JDK」如果设错，会出现**命令行能正常编译、但 IDEA 里满屏飘红**的现象。

---

## 4. 验证

### 4.1 目录内外隔离

```bash
$ cd ~/Desktop/personal/fullstack-mall && java -version
openjdk version "21.0.12" 2026-07-21 LTS
OpenJDK Runtime Environment Temurin-21.0.12+8 (build 21.0.12+8-LTS)

$ cd ~ && java -version
openjdk version "1.8.0_452"
OpenJDK Runtime Environment Corretto-8.452.09.1
```

### 4.2 Maven 运行时

```bash
$ mvn -v
Apache Maven 3.6.3
Java version: 21.0.12, vendor: Eclipse Adoptium, runtime: .../temurin-21.jdk/Contents/Home
```

### 4.3 完整构建

```bash
$ mvn -B -f backend/pom.xml clean package

[INFO] fullstack-mall-backend ..... SUCCESS [ 15.352 s]
[INFO] fullstack-mall-contract .... SUCCESS [01:30 min]
[INFO] fullstack-mall-service ..... SUCCESS [02:03 min]
[INFO] BUILD SUCCESS
[INFO] Total time: 03:49 min
```

### 4.4 产物核验

不能只看 `BUILD SUCCESS`，还需确认字节码确实是 21：

```bash
# class 文件 major version 65 == Java 21
$ unzip -p backend/service/target/fullstack-mall-service-0.0.1-SNAPSHOT.jar \
    BOOT-INF/classes/<任意>.class | od -An -tu1 -j6 -N2
major version: 65
```

- fat jar 55MB，`spring-boot-maven-plugin` repackage 正常
- 8 个单元测试全部通过

---

## 5. 踩过的坑

### 5.1 `java_home -v 21` 找不到时不报错，而是静默降级

这是本次最需要警惕的一点。在只装了 JDK 8 的机器上：

```bash
$ /usr/libexec/java_home -v 21
/Library/Java/JavaVirtualMachines/amazon-corretto-8.jdk/Contents/Home   # 返回了 JDK 8！
$ echo $?
0                                                                        # 退出码还是 0！
```

它**没有**报 "Unable to find any JVMs matching version"，而是返回了唯一存在的那个 JDK。

后果：如果 `.envrc` 只写 `export JAVA_HOME=$(/usr/libexec/java_home -v 21)` 并用"是否为空"来判断，
守卫永远不会触发，会悄悄把 `JAVA_HOME` 设成 JDK 8，然后你在 Maven 里看到一个莫名其妙的
`invalid target release: 21`，还以为是 pom 配错了。

**因此 §3.3 的脚本必须校验 `$JAVA_HOME/release` 里的真实版本号，不能只判空。**
读 `release` 文件是纯文本匹配，比启动一次 JVM 跑 `java -version` 快得多，适合每次 `cd` 都执行。

### 5.2 后台 / 非交互 shell 装不了 cask

见 §3.1 的警告。`brew install --cask temurin@21` 最后一步需要 sudo 交互。

### 5.3 并发执行 brew 会撞下载锁

同时跑多个 `brew install --cask temurin@21`，后发起的会报：

```
Error: A `brew install --cask temurin@21` process has already locked
       ...OpenJDK21U-jdk_aarch64_mac_hotspot_21.0.12_8.pkg.incomplete.
       Gave up after waiting 180 seconds.
```

这不是真错误，只是自己撞自己。锁是 flock 加在 `.incomplete` 文件上的，进程退出自动释放，
不会留下需要手工清理的锁文件，也不会损坏已下载的部分。**一次只跑一个即可。**

### 5.4 Maven 3.6.3 兼容性（虚惊一场）

实施前担心 2019 年发布的 Maven 3.6.3 内置的 Guice/ASM 在 JDK 21 上有兼容问题。
**实测完整构建通过，编译、测试、repackage 全部正常，无需升级 Maven。**

---

## 6. 日常维护

- **修改 `.envrc` 后必须重新 `direnv allow`** —— direnv 按内容哈希授权，改动即失效，它会在终端给出提示。
- **新开终端才会加载 hook** —— 如果当前终端窗口是配置 direnv 之前打开的，`cd` 进项目不会自动切换，重开一个即可。
- **`.envrc` 建议提交到仓库**，重新 clone 后只需 `direnv allow` 一次。注意其中 `/usr/libexec/java_home` 是 macOS 专有路径，Linux 环境需另行适配（脚本已包含 Homebrew openjdk@21 路径作为兜底）。
- **JDK 21 被卸载或升级后**，`.envrc` 会明确报错提示重装，而不是静默退回 JDK 8。

---

## 附：环境版本速查

| 组件 | 版本 | 路径 |
|---|---|---|
| JDK（本项目） | Eclipse Temurin 21.0.12 | `/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home` |
| JDK（全局默认） | Amazon Corretto 1.8.0_452 | `/Library/Java/JavaVirtualMachines/amazon-corretto-8.jdk/Contents/Home` |
| direnv | 2.37.1 | `/opt/homebrew/bin/direnv` |
| Maven | 3.6.3 | `/opt/maven` |
| Spring Boot | 3.5.16 | — |
