# StatGlass 简体中文版

在 Mac 菜单栏查看 CPU、GPU、内存和网速，打开中文仪表盘回看功耗、温度和进程历史。

**[下载简体中文版 ZIP（约 22 MB）](https://github.com/wen-486/StatGlass-zh-CN/releases/download/v0.18.3-zh.1/StatGlass-0.18.3-zh-CN-arm64.zip)**　·　[发行说明与校验值](https://github.com/wen-486/StatGlass-zh-CN/releases/tag/v0.18.3-zh.1)　·　[下载源码补丁](https://github.com/wen-486/StatGlass-zh-CN/releases/download/v0.18.3-zh.1/StatGlass-0.18.3-zh-CN.patch)

适用于 **Apple Silicon（M1 及后续芯片）和 macOS 26 或更高版本**。本项目基于 [StatGlass v0.18.3](https://github.com/steamfield/statglass/tree/v0.18.3) 制作，由第三方维护。

> [!IMPORTANT]
> 这是非官方构建，使用本地临时签名（ad hoc），没有开发者 ID 签名或 Apple 公证。macOS 可能阻止打开。若无法确认来源，请保留系统保护并选择[自行编译](#应用补丁)或使用[官方原版](https://github.com/steamfield/statglass/releases/tag/v0.18.3)。

![中文总览，包含系统信息、CPU 和 GPU 曲线及进程排行](docs/overview.png)

*页面截图使用模拟数据，展示中文版布局。设备、读数及开关状态均为示例。*

## 安装与使用

1. 下载上方的 **arm64.zip** 文件。GitHub 自动生成的 Source code 压缩包只包含本仓库的补丁与文档。
2. 如果已安装 StatGlass，先从菜单栏退出应用，并备份原版应用和需要保留的历史记录。中文版沿用上游应用标识，与原版共用本机数据。
3. 解压后将 `StatGlass.app` 拖入「应用程序」，从访达打开。点击菜单栏监控图标，在弹出面板中选择「打开仪表盘」。
4. 在「设置 → 菜单栏」调整显示项目，在「设置 → 监控」调整采样间隔。安装上游更新可能覆盖汉化。

<details>
<summary><strong>查看设置页截图</strong></summary>

![中文设置页面，展示更新、启动、外观和单位](docs/settings.png)

</details>

<details>
<summary><strong>校验下载文件</strong></summary>

将发行页的 ZIP、补丁和 [SHA256SUMS](https://github.com/wen-486/StatGlass-zh-CN/releases/download/v0.18.3-zh.1/SHA256SUMS) 放在同一目录。在该目录运行以下命令，两项都应显示 OK。

```sh
shasum -a 256 -c SHA256SUMS
```

只下载 ZIP 时，可执行 `shasum -a 256 StatGlass-0.18.3-zh-CN-arm64.zip` 并与发行页核对。校验值用于检查文件完整性，不能代替开发者身份验证。

</details>

## 汉化范围

| 界面 | 覆盖内容 |
| --- | --- |
| 菜单栏 | 右键菜单、弹出面板、常用操作 |
| 总览与监控 | CPU、GPU、内存、功耗与传感器、网络、磁盘、电池 |
| 设置 | 通用、外观、采样、历史记录、访问权限 |
| 其他页面 | 进程、时间线、提醒、主机与容器的主要标签和操作 |

部分动态状态、错误消息、图表日期及高级功能说明仍为英文。进程名、设备标识、路径和命令保留原文。补丁直接修改界面文案，没有添加运行时语言切换器。

## 应用补丁

在一个空目录中运行以下命令。使用 Git 检查补丁是否适用，通过后再写入源码。

```sh
git clone --depth 1 https://github.com/wen-486/StatGlass-zh-CN.git
git clone --branch v0.18.3 --depth 1 https://github.com/steamfield/statglass.git
cd statglass
patch_file=../StatGlass-zh-CN/StatGlass-0.18.3-zh-CN.patch
git apply --check "$patch_file" && git apply "$patch_file"
git diff --stat
```

已在上游提交 [0fd64ba](https://github.com/steamfield/statglass/commit/0fd64ba2631e51416973f3026c2633c7540d1430) 对应的源码上验证，补丁涉及 286 个文件。其他版本可能存在冲突。如果检查失败，请先核对版本和本地改动。

## 预览与构建

上游桌面版面向 Apple Silicon Mac 和 macOS 26 及以上版本。请按上游的 [package.json](https://github.com/steamfield/statglass/blob/v0.18.3/package.json) 和 [Rust 工具链配置](https://github.com/steamfield/statglass/blob/v0.18.3/rust-toolchain.toml) 准备环境。编译 macOS 应用还需要安装 Xcode 命令行工具。

在上一步的 `statglass` 目录中安装依赖，使用模拟数据预览界面。

```sh
bun install --frozen-lockfile
bun run dev:fast
```

预览完成后按 Control+C 停止服务。要构建本地应用，可使用上游的 [打包脚本](https://github.com/steamfield/statglass/blob/v0.18.3/scripts/build-app.sh)。

```sh
APPLE_SIGNING_IDENTITY=- bun run build:app --bundles app
```

本地构建使用临时签名，不含官方开发者签名和 Apple 公证。替换现有应用前，请先退出 StatGlass 并备份原版。安装官方更新可能覆盖汉化。

## 撤销补丁

在同一个源码目录中执行以下命令。此操作仅还原源码，已经安装的应用需要另行恢复。

```sh
patch_file=../StatGlass-zh-CN/StatGlass-0.18.3-zh-CN.patch
git apply --reverse --check "$patch_file" && git apply --reverse "$patch_file"
```

## 致谢与许可

感谢 [steamfield/statglass](https://github.com/steamfield/statglass) 的作者和贡献者。上游代码及本仓库的汉化补丁遵循 [Apache License 2.0](LICENSE)。本补丁的改动包括中文界面文案、菜单标签和部分动态文本格式化。
