# MyAgents — 安装指南

> 本文档为 Agent 可执行格式。按步骤顺序执行，每步验证通过后再进入下一步。

## 第 1 步：环境检测

**执行以下命令**，根据输出判断操作系统和架构。

```bash
uname -s    # 操作系统: Darwin=macOS, Linux=Linux, CYGWIN/MINGW=Windows
uname -m    # 架构: x86_64=Intel/amd64, arm64/aarch64=Apple Silicon/ARM64
```

根据检测结果，跳到对应的安装章节：

| uname -s | uname -m | 安装章节 |
|----------|----------|---------|
| `Darwin` | `arm64` | [macOS Apple Silicon](#macos-apple-silicon) |
| `Darwin` | `x86_64` | [macOS Intel](#macos-intel) |
| `Linux` | `x86_64` | [Linux 安装](#linux-安装) |
| `Linux` | `aarch64` | [Linux 安装](#linux-安装) |
| `CYGWIN*` / `MINGW*` / `MSYS*` | `x86_64` | [Windows](#windows) |

---

## macOS Apple Silicon

### 方式一：下载 DMG（推荐）

```bash
# 下载最新 DMG
LATEST_TAG=$(curl -s https://api.github.com/repos/hAcKlyc/MyAgents/releases/latest | grep '"tag_name"' | sed 's/.*"tag_name": "\(.*\)",.*/\1/')
curl -LO "https://github.com/hAcKlyc/MyAgents/releases/download/${LATEST_TAG}/MyAgents_${LATEST_TAG#v}_aarch64.dmg"
```

挂载 DMG 并将 `MyAgents.app` 拖入 `/Applications/`：

```bash
hdiutil attach "MyAgents_"*.dmg
cp -R "/Volumes/MyAgents/MyAgents.app" /Applications/
hdiutil detach "/Volumes/MyAgents"
```

### 方式二：源码编译

```bash
git clone https://github.com/hAcKlyc/MyAgents.git
cd MyAgents
./setup.sh
./build_macos.sh
```

构建产物 DMG 位于 `src-tauri/target/aarch64-apple-darwin/release/bundle/dmg/`。

---

## macOS Intel

### 方式一：下载 DMG（推荐）

```bash
LATEST_TAG=$(curl -s https://api.github.com/repos/hAcKlyc/MyAgents/releases/latest | grep '"tag_name"' | sed 's/.*"tag_name": "\(.*\)",.*/\1/')
curl -LO "https://github.com/hAcKlyc/MyAgents/releases/download/${LATEST_TAG}/MyAgents_${LATEST_TAG#v}_x86_64.dmg"
hdiutil attach "MyAgents_"*.dmg
cp -R "/Volumes/MyAgents/MyAgents.app" /Applications/
hdiutil detach "/Volumes/MyAgents"
```

### 方式二：源码编译

```bash
git clone https://github.com/hAcKlyc/MyAgents.git
cd MyAgents
./setup.sh
./build_macos.sh
```

---

## Linux 安装

**检测发行版**：

```bash
cat /etc/os-release 2>/dev/null | grep -E '^ID='
```

### Arch Linux / Manjaro

#### 方式一：AUR 安装（推荐）

```bash
# 检查是否有 AUR helper
if command -v yay &>/dev/null; then
    yay -S myagents
elif command -v paru &>/dev/null; then
    paru -S myagents
else
    echo "请先安装 yay 或 paru: https://wiki.archlinux.org/title/AUR_helpers"
    exit 1
fi
```

#### 方式二：AppImage

```bash
# 下载 AppImage
LATEST_TAG=$(curl -s https://api.github.com/repos/hAcKlyc/MyAgents/releases/latest | grep '"tag_name"' | sed 's/.*"tag_name": "\(.*\)",.*/\1/')
curl -LO "https://github.com/hAcKlyc/MyAgents/releases/download/${LATEST_TAG}/MyAgents_${LATEST_TAG#v}_amd64.AppImage"
chmod +x "MyAgents_"*.AppImage
```

#### 方式三：源码编译

安装系统依赖：

```bash
sudo pacman -S --needed base-devel rust nodejs npm webkit2gtk-4.1 openssl gtk3 libayatana-appindicator librsvg patchelf fuse2
```

克隆并构建：

```bash
git clone https://github.com/hAcKlyc/MyAgents.git
cd MyAgents
./setup.sh
./build_linux.sh
```

构建产物：
- deb：`src-tauri/target/x86_64-unknown-linux-gnu/release/bundle/deb/MyAgents_*.deb`

### Ubuntu / Debian

#### 方式一：deb 包安装（推荐）

```bash
# 下载最新 deb 包
LATEST_TAG=$(curl -s https://api.github.com/repos/hAcKlyc/MyAgents/releases/latest | grep '"tag_name"' | sed 's/.*"tag_name": "\(.*\)",.*/\1/')
curl -LO "https://github.com/hAcKlyc/MyAgents/releases/download/${LATEST_TAG}/MyAgents_${LATEST_TAG#v}_amd64.deb"

# 安装
sudo dpkg -i "MyAgents_"*.deb
sudo apt-get install -f -y  # 自动补齐缺失依赖
```

#### 方式二：AppImage 便携方式

```bash
# 下载 AppImage
LATEST_TAG=$(curl -s https://api.github.com/repos/hAcKlyc/MyAgents/releases/latest | grep '"tag_name"' | sed 's/.*"tag_name": "\(.*\)",.*/\1/')
curl -LO "https://github.com/hAcKlyc/MyAgents/releases/download/${LATEST_TAG}/MyAgents_${LATEST_TAG#v}_amd64.AppImage"
chmod +x "MyAgents_"*.AppImage
```

运行：

```bash
./MyAgents_*.AppImage
# 如果报 FUSE 错误（常见于 Docker/无 FUSE 内核），使用：
# ./MyAgents_*.AppImage --appimage-extract-and-run
```

#### 方式三：源码编译

安装系统依赖：

```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential libssl-dev libgtk-3-dev \
    libayatana-appindicator3-dev librsvg2-dev \
    libwebkit2gtk-4.1-dev patchelf pkg-config
```

克隆并构建：

```bash
git clone https://github.com/hAcKlyc/MyAgents.git
cd MyAgents
./setup.sh
./build_linux.sh
```

构建产物：
- deb：`src-tauri/target/x86_64-unknown-linux-gnu/release/bundle/deb/MyAgents_*.deb`

### 安装后验证

安装完成后，通过以下方式确认程序可用：

```bash
# AUR 安装
ls -la /opt/myagents/MyAgents.AppImage

# deb 安装
which myagents

# AppImage
ls -la ./MyAgents_*.AppImage
```

---

## Windows

### 方式一：下载 NSIS 安装包（推荐）

```powershell
# 在 PowerShell 中执行
$latestTag = (Invoke-RestMethod "https://api.github.com/repos/hAcKlyc/MyAgents/releases/latest").tag_name
$zipName = "MyAgents_${latestTag}_x64-setup.exe"
Invoke-WebRequest "https://github.com/hAcKlyc/MyAgents/releases/download/$latestTag/$zipName" -OutFile $zipName
Start-Process $zipName -Wait
```

### 方式二：源码编译

**前置条件**：
- Node.js >= 22.0.0（https://nodejs.org）
- Rust >= 1.81（https://rustup.rs，安装时选择 MSVC 工具链）
- Visual Studio Build Tools（安装 "Desktop development with C++"）

```powershell
git clone https://github.com/hAcKlyc/MyAgents.git
cd MyAgents

npm install
npm run build:server
npm run build:bridge
npm run build:cli
npm run build:web

npx tauri build
```

构建产物位于 `src-tauri/target/x86_64-pc-windows-msvc/release/bundle/nsis/`。

---

## 第 2 步：打开 MyAgents

安装完成后，启动应用程序：

### macOS

```bash
open /Applications/MyAgents.app
```

或在 Launchpad / Finder → Applications 中双击 **MyAgents**。

### Linux

根据安装方式选择对应的启动命令：

```bash
# AUR / deb 安装（已注册桌面入口）
myagents

# 或在应用菜单中搜索 "MyAgents" 点击打开

# AppImage
./MyAgents_*.AppImage
```

### Windows

在开始菜单搜索 **MyAgents** 点击打开，或运行：

```powershell
Start-Process "$env:LOCALAPPDATA\Programs\MyAgents\MyAgents.exe"
```

---

## 第 3 步：首次运行

应用启动后：

1. 在设置页配置 **Anthropic API Key**
2. 选择一个模型（默认 Sonnet）
3. 开始对话

如需配置 IM Bot（Telegram / 飞书 / 钉钉）或定时任务，请参考项目文档 `specs/` 目录下的相关技术文档。
