# Clack Clack 开发与构建

> 面向开发者。用户向的介绍与下载说明见 [README.md](../README.md)。

## 安装包目录

安装包按版本保存在 `artifacts/公开配音版-<版本>/`，每个目录包含：

- `...macOS-arm64.dmg`：Apple 芯片 Mac（M1 及更新）
- `...macOS-intel.dmg`：Intel 芯片 Mac（未在 Intel 真机上验证，有问题请反馈）
- `...Windows-x64-setup.exe`：Windows 10/11 64 位
- `...Windows7-x64-setup.exe`：Windows 7 SP1 64 位（独立离线安装包，已内置 WebView2 运行时与系统兼容支持）

## 浏览器预览

```sh
npm ci
npm run dev
```

打开 `http://127.0.0.1:1420`。浏览器模式只能响应页面内键鼠，界面会标记为演示；不具备系统全局监听能力。

## macOS 开发与构建

需要 Node.js 22、稳定版 Rust 和 Xcode Command Line Tools。首次安装工具链见 [Rust 官方网站](https://rustup.rs/) 与 [Tauri 环境要求](https://v2.tauri.app/start/prerequisites/)。

```sh
npm ci
sh scripts/dev.sh
```

在 macOS 上测试输入监控时，先用下方的本地证书运行 `sh scripts/build-dev-app.sh`，再用 `sh scripts/dev.sh` 打开固定签名的 **Clack Clack Dev.app**。首次在「系统设置 → 隐私与安全性 → 输入监控」中授权。修改代码后退出 App，重复构建和启动即可。需要热重载时可用 `sh scripts/dev.sh --hot`，它使用单独的调试程序。

本机自用时，首次运行以下命令，在登录钥匙串中创建 `Mossling Local Development` 代码签名身份。已有身份会直接复用。私钥设置为不可导出，证书仅用于代码签名。请保留这条钥匙串记录。

```sh
python3 scripts/setup-macos-signing.py
```

每次构建并测试：

```sh
sh scripts/build-macos.sh
```

构建脚本可识别本次开发会话安装在 `/tmp/mossling-toolchain` 的 Rust；系统清理临时目录后，开发者需使用自己的 Rust 安装。已构建的应用不依赖此工具链。

构建产物位于 `src-tauri/target/release/bundle/macos/Clack Clack.app`。构建脚本自动查找本机已有的签名身份，也支持通过 `APPLE_SIGNING_IDENTITY` 显式选择自己的 Apple 证书。对于首次试编且尚未配置证书的环境，脚本会标记产物使用临时签名。

当 `artifacts/Clack Clack.app` 已使用证书签名，构建脚本会校验新旧应用的签名完整性、应用标识，并用 macOS 的 `codesign` 检查两者是否互相满足对方的指定要求（designated requirement）。校验失败时构建返回错误。若日常使用的应用在其他位置，可以显式指定：

```sh
sh scripts/build-macos.sh --update-from "/Applications/Clack Clack.app"
```

校验通过后再替换原位置的应用。系统对输入监控的最终判定可在应用设置中查看。[Apple 关于跨版本代码身份的说明](https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements/)

## Windows 构建

需要 Tauri 官方列出的 MSVC C++ 工具链、Rust 与 WebView2。在 Windows 上执行：

```sh
npm ci
npm test
npm run tauri -- build --bundles nsis
```

`.github/workflows/check.yml` 包含 macOS/Windows 构建流程。该流程文件存在不代表已经在远程运行成功。Linux 本次仅提供未支持提示，未实现全局监听。

## 验证

```sh
npm test
npm run build
cargo test --locked --manifest-path src-tauri/Cargo.toml
```

纯逻辑测试覆盖组合键释放、重复事件、帧间短按、隐私清理、暂停/权限丢失、输入缓存上限及设置保存。真实全局监听、系统权限、多显示器、游戏和长期功耗仍需在目标设备验证。

## 结构

- `src/`：猫咪绘制、键盘布局、动作模型、设置界面与桌面/浏览器桥接。
- `src-tauri/src/input.rs`：有限内存输入聚合与隐私状态。
- `src-tauri/src/platform/`：各系统的只读输入监听和权限。
- `src-tauri/src/lib.rs`：透明窗口、菜单栏、穿透、设置命令。
- `docs/DESIGN.md`：需求、数据流、验收范围与来源说明。

## 许可

本软件免费提供个人日常使用，后续计划开放自愿捐赠渠道支持项目持续维护。第三方工具依赖遵循各自许可证。
