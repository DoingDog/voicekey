# VoiceKey 快速构建指南

> 目标：从零到「跑起来 / 出安装包」的最短路径。内容按仓库脚本实物核对（`build.sh`、`app/`、`android/`、`ios/`、`.github/workflows/release.yml`）。
> 快照版本：`v1.14.0`，commit `c906e53`（2026-12-06 10:56 UTC，来自 `willflier/voicekey`）——含「个人词表 / 自定义替换」与「从纠正中学习」两项新功能。工作区版本号见根 `Cargo.toml` 的 `workspace.package.version` 与 `app/src-tauri/tauri.conf.json`（仍是 `1.14.0`，未随提交发版）。

> 本次跟进的提交：`3f10aeb` 个人词表与自定义替换（#65）、`c906e53` 从我的纠正中学习（#67）。
> 新增模块 `crates/core/src/lexicon.rs`（词表替换：最长匹配优先、单次扫描、区分大小写；上限 200 条规则）与 `crates/core/src/learn.rs`（最近 10 条上屏记录、24 小时 TTL、LCS 差异提取规则），桌面端与 Android 共用同一份 `core` 实现，**构建流程与依赖都没有变化**，按下面的步骤照旧编译即可。
> 桌面端新增 Tauri 命令 `remember_insertion` / `learn_recent` / `learn_diff` / `learn_add` / `learn_clear` / `paste_or_copy`；设置项 `replacements` 与 `learn_from_corrections`（默认开启，老配置缺字段时自动补空）。

## 0. 先选端

| 端 | 源码位置 | 构建入口 | 主要产物 | 首次耗时 |
|---|---|---|---|---|
| 桌面端（现行，Tauri + Svelte） | `app/`、`crates/` | `cd app && npx tauri build` | macOS `VoiceKey.app` / Windows `.exe` `.msi` | 10–25 分钟 |
| macOS 原生 Swift（旧实现，仅 macOS 15+） | `Sources/VoiceKey` | `./build.sh` | `build/VoiceKey.app` | 5–10 分钟 |
| Android（无障碍语音输入） | `android/`、`android/rust` | `android/build-rust.sh` + `./gradlew` | `app-release.apk` | 10–20 分钟 |
| iOS（键盘 + 主 App） | `ios/` | `ios/build.sh` | `ios/build/VoiceKey.ipa` | 30–60 分钟（librime 很慢） |

桌面端和 Android / iOS 共用 `crates/core`（识别引擎）与 `crates/platform`（快捷键、上屏）。

## 1. 前置条件

| 需要 | 版本 | 用在哪 |
|---|---|---|
| Rust stable | 1.80+ 即可 | 全部（桌面、Android、iOS、命令行工具） |
| Node.js | 22+ | 桌面端 UI |
| CMake | 3.5 以上（CMake 4 也行） | `audiopus_sys` 从源码编 libopus |
| C 编译器 | macOS: Xcode 15+ 的命令行工具；Windows: MSVC 生成工具 | 同上 |
| Xcode | 15+（`swift-tools-version:6.0`、`platforms: .macOS(.v15)`） | macOS Swift 版、iOS |
| XcodeGen | 最新 | iOS 生成工程 |
| JDK 17 + Android SDK 36 + NDK `27.1.12297006` | — | Android |
| `cargo-ndk` | 最新 | Android native |
| Ninja | 最新 | iOS 编 librime |

一次装齐（macOS）：

```bash
xcode-select --install
brew install node cmake ninja xcodegen
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Windows 桌面端：装 Visual Studio 生成工具（勾「使用 C++ 的桌面开发」）+ Rust 的 `x86_64-pc-windows-msvc` 工具链 + Node 22；WebView2 在 Win10/11 自带。

## 2. 桌面端（最快看到效果）

```bash
cd app
npm ci                       # 依赖见 app/package.json（Svelte 5 + Vite 8 + Tauri 2）
npx tauri dev                # 开发模式，UI 热更新，dev 端口固定 1420
```

出包：

```bash
# macOS 通用包（Apple 芯片 + Intel）
npm ci && npx tauri build --target universal-apple-darwin

# macOS 单架构 / 只出 .app（最快）
npx tauri build --bundles app

# Windows：nsis 安装包 + msi
npx tauri build
```

产物：

| 平台 | 路径 |
|---|---|
| macOS | `target/release/bundle/macos/VoiceKey.app`（加了 `--target` 则是 `target/<triple>/release/bundle/macos/VoiceKey.app`） |
| Windows | `target/release/bundle/nsis/*-setup.exe`、`target/release/bundle/msi/*.msi` |

要点：

- UI 是 Svelte，必须先有 `app/dist`（`tauri.conf.json` 的 `frontendDist: "../dist"`）。手工 `cargo build` 会拿不到界面，请走 `tauri` CLI。
- 根 `Cargo.toml` 是 workspace，成员含 `app/src-tauri`；在**仓库根**构建才会吃到 `.cargo/config.toml` 的三个环境变量（`LIBOPUS_NO_PKG=1`、`CMAKE_POLICY_VERSION_MINIMUM=3.5`、`MACOSX_DEPLOYMENT_TARGET=13.0`），否则 libopus 可能走 pkg-config 失败。
- 首次构建大头是 Rust 依赖 + 从源码静态编译 libopus（`audiopus_sys` 的 `static` 特性），不需要 Homebrew 装 opus。
- macOS 权限：辅助功能（监听快捷键、上屏）+ 麦克风。Tauri 打包默认 ad-hoc 签名（`signingIdentity: "-"`），**每次重建授权都会掉**；要保住授权就用固定自签名证书：`Scripts/gen-cert.sh <输出目录>` 生成（得到 `voicekey.p12` 和密码文件，证书 CN 为 `VoiceKey Self-Signed`），导入钥匙串后在 `--config` 里指定 `bundle.macOS.signingIdentity`。
- 开发时若白屏：确认 `npm run dev` 起来且 1420 端口没被占（`strictPort: true`，被占会直接失败）。

## 3. macOS 原生 Swift 版（旧实现）

```bash
./build.sh
```

脚本做四件事，顺序不要打乱：

1. `Scripts/opus.sh` — 下载 opus 1.5.2 源码，分别按 arm64 / x86_64 编译，`lipo` 成通用静态库 `build/opus/libopus.a`（已有就跳过）
2. `xcrun swift build -c release --arch arm64 --arch x86_64`
3. `Scripts/icon.swift` 生成图标 → `build/AppIcon.icns`（脚本未改就复用）
4. 组装 `build/VoiceKey.app`（写 Info.plist，`LSUIElement`、最低 macOS 15.0）并 `codesign`

可用环境变量：`VERSION`（默认 0.1）、`BUILD`（默认 1）、`SIGN_IDENTITY`（默认取钥匙串里第一个 Apple Development，没有则 ad-hoc）。

依赖：Xcode 15+（`Package.swift` 要求 `swift-tools-version:6.0`、macOS 15）、`curl` / `shasum` / `lipo` / `sips` / `iconutil`（都在 Xcode 命令行工具里）。

打 DMG：

```bash
Scripts/dmg.sh out.dmg build/VoiceKey.app build/AppIcon.icns
```

## 4. Android

```bash
# 1) Rust → libvoicekey.so
export ANDROID_HOME="$HOME/Library/Android/sdk"          # 没有就 export 到你的 SDK
export ANDROID_NDK_HOME="$ANDROID_HOME/ndk/27.1.12297006"
cargo install cargo-ndk --locked
cd android && ./build-rust.sh
# 产物：android/app/src/main/jniLibs/arm64-v8a/libvoicekey.so

# 2) APK
cd android && ./gradlew :app:assembleRelease
# 产物：android/app/build/outputs/apk/release/app-release.apk
```

要点：

- `build-rust.sh` 在没显式给 `ANDROID_NDK_HOME` 时会去 `$ANDROID_HOME`（默认 `/opt/homebrew/share/android-commandlinetools`）挑**最高版本** NDK；机器上有多个 NDK 时务必显式指定，和 `app/build.gradle.kts` 的 `ndkVersion = "27.1.12297006"` 对齐。
- 只出 arm64（`abiFilters += "arm64-v8a"`），`minSdk 26` / `compileSdk 36`，Gradle 会要 `platforms;android-36`、`build-tools;36.0.0`、`ndk;27.1.12297006`。
- 签名：放 `android/keystore.properties`（`storeFile` / `storePassword` / `keyAlias` / `keyPassword`）就用 release 签名，没有则用 debug 签名；要强制 release 签名加 `-PvkRequireSigning=true`，缺 keystore 会直接报错而不是悄悄出 debug 包。
- 版本号：默认 `versionCode 7` / `versionName 0.5.1`，可覆盖：
  `./gradlew :app:assembleRelease -PvkVersionCode=11401 -PvkVersionName=1.14.1`
- 生成 wrapper / 权限问题：`chmod +x gradlew`；首次构建 Gradle 要联网拉依赖。

## 5. iOS（最重，需要真实 Apple 开发者签名）

```bash
rustup target add aarch64-apple-ios aarch64-apple-ios-sim x86_64-apple-ios
brew install xcodegen cmake ninja

cd ios
./build.sh                 # → ios/build/VoiceKey.ipa
./build.sh --unsigned      # → ios/build/VoiceKey-unsigned.ipa（自行重签）
./build.sh <设备UDID>      # 出包并装到设备（xcrun devicectl）
```

`build.sh` 内部顺序：

1. `VoiceKeyCore/build-xcframework.sh` — `crates/core` 编成 `VoiceKeyCoreFFI.xcframework`（真机 arm64 + 模拟器 arm64/x86_64）
2. `Pinyin/build-xcframework.sh` — 编 librime `1.17.0`（commit `33e7814`）+ octagram 插件，依赖 boost `1.89.0`、leveldb、marisa、yaml-cpp、opencc，产出 `RimeFFI.xcframework`
3. `Pinyin/build-data.sh` — 用同版本 `rime_deployer` 预编译雾凇拼音词库（tag `2026.06.30`），产出 `Sources/Pinyin/RimeData`
4. `xcodegen generate` → `xcodebuild archive` → `xcodebuild -exportArchive`（`ExportOptions.plist`，`-allowProvisioningUpdates`）

坑（按踩到的概率排序）：

- `ios/project.yml` 里 `DEVELOPMENT_TEAM: 69GW9UBCN2` 是上游作者的 Team ID，改成你自己的；App 与键盘扩展都要 App Group `group.do.j3.voicekey`（`App/App.entitlements`、`Keyboard/Keyboard.entitlements`）。
- `Pinyin/RimeFFI.xcframework`、`Pinyin/Sources/Pinyin/RimeData`、`VoiceKeyCore/VoiceKeyCoreFFI.xcframework` 都在 `.gitignore` 里，**不入库**，必须由脚本生成；`VoiceKeyCore/rust/target` 同理。
- `Pinyin/build-xcframework.sh` 读死了一个本地路径 `/tmp/utfcpp-4.0.5/source/utf8`（utf8-cpp 头文件，octagram 需要）。先准备好：把 utfcpp v4.0.5 源码解到 `/tmp`，目录名保持 `utfcpp-4.0.5`。
- 第一次编 librime 要拉 boost / librime / rime-ice，网络不好会很慢，脚本对 boost 和 rime-ice 做了 sha256 校验，断点会重下。
- 装到手机上后，**已经在跑的键盘进程不会换成新版本**：到「设置 › 通用 › 键盘 › 键盘 › VoiceKey」删除再重新添加。
- 语音和跨进程通信要「允许完全访问」；不开也能本地打字。

## 6. 命令行测试识别（不启动 GUI）

```bash
cargo run -p voicekey-core --bin vk-test -- doubao|doubaopolish file.wav
```

- 渠道名：`doubao` | `wetype` | `qwen` | `baidu` | `sogou` | `iflytek` | `chatterfly` | `qwenapp` | `bageshuo`
- WAV 需要 16kHz 单声道
- 需登录的渠道用环境变量传 Cookie：`VOICEKEY_QWENAPP`、`VOICEKEY_BAGESHUO`

## 7. 出正式发布包

CI 的触发方式（`.github/workflows/release.yml`）：

```bash
git tag v1.14.1 && git push origin v1.14.1
```

CI 会做：macOS 通用 `.dmg`、Windows `x64-setup.exe` / `.msi`、Android 签名 `.apk`，外加应用内更新所需的 `latest.json`（桌面）与 `android.json`（Android）。

需要的 Secrets：`TAURI_SIGNING_PRIVATE_KEY`、`TAURI_SIGNING_PRIVATE_KEY_PASSWORD`；macOS 固定签名证书 `MACOS_CERTIFICATE` / `MACOS_CERTIFICATE_PASSWORD`（`Scripts/gen-cert.sh <目录>` 生成的 p12 的 base64 及其密码）；Android 四个 `ANDROID_KEYSTORE_BASE64`、`ANDROID_KEYSTORE_PASSWORD`、`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`。tag 构建缺任何一个都会失败。

版本约束：

- Android `versionCode` 由 tag 推导：`vX.Y.Z` → `X*10000 + Y*100 + Z`（`v1.8.0` → 10800），所以 minor / patch 都不能超过 99，且必须大于现有值。
- 签名一旦确定不能换，换了老用户只能卸载重装。
- 手动出测试包可在 Actions 里 `workflow_dispatch`，填可选 `versionCode` / `versionName`。

## 8. 故障速查

| 症状 | 原因 | 处理 |
|---|---|---|
| `audiopus_sys` 编译失败 / 找不到 opus | 缺 CMake 或 C 编译器；或没在仓库根构建导致 `.cargo/config.toml` 没生效 | 装 cmake + 编译工具链，在仓库根目录构建 |
| `tauri dev` 白屏 | `app/dist` 没生成，或 1420 端口被占（`strictPort`） | `npm run build`；腾出 1420 端口 |
| macOS 快捷键没反应 | 没给辅助功能授权；或 ad-hoc 重建后授权失效 | 系统设置 › 隐私与安全性 › 辅助功能重新勾选；长期用固定证书 |
| `codesign` 报 `errSecInternalComponent` | keychain 锁着 / 无头会话 | `security unlock-keychain -p <pw> <keychain>`，或交互式重跑 |
| `./build.sh` 卡在 opus 下载 | 需要访问 downloads.xiph.org | 科学上网，或预先放好 `build/opus/libopus.a` |
| Android `NDK not found` | 多 NDK 或缺 `ANDROID_NDK_HOME` | 显式 `export ANDROID_NDK_HOME=.../ndk/27.1.12297006` |
| `./gradlew` 权限不足 | 快照解压丢了执行位 | `chmod +x gradlew` |
| iOS librime 编译失败 | 缺 ninja；或 CMake 4 的策略报错；或 `/tmp/utfcpp-4.0.5` 不存在 | 装 ninja；脚本已设 `CMAKE_POLICY_VERSION_MINIMUM=3.5`；准备好 utfcpp |
| iOS 装不上 / 签名错 | Team ID 是别人的，或没有 App Group | 改 `ios/project.yml` 的 `DEVELOPMENT_TEAM`，确认两个 entitlements 里的 App Group |

## 9. 这份代码是怎么到本机上的

`git clone` 在本机被 TLS 层挡住了（`schannel: AcquireCredentialsHandle failed: SEC_E_NO_CREDENTIALS`，git 与 curl 的 HTTPS 都失败），因此改用 GitHub 的 commit zip 快照落到 `D:\File\Git\VoiceKey`：

- 当前内容与 `willflier/voicekey` 的 `c906e53` 逐文件一致（313 个文件，无缺无多），比 `SSSimpleC/VoiceKey` 的 `780d5df` 多两个提交（#65 个人词表、#67 从纠正中学习）
- 但**没有 `.git` 历史**；需要历史时在网络正常的机器上 `git clone https://github.com/willflier/voicekey` 覆盖即可
- 上游 fork 链条：`willflier/voicekey` ← `anyshu/voicekey` ← 原 `J3n5en/voicekey`
- 跟进更新只需重下 `https://codeload.github.com/willflier/voicekey/zip/<commit>` 解压覆盖，本文件不受影响
