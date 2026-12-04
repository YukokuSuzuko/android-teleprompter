![Android Teleprompter v1.4.1 Banner & Adaptive Icons](docs/images/banner_icon.png)

# Android Teleprompter（提词器）

一款简洁好用的 **纯中文离线 AI 实时语音跟读 Android 提词器**，适用于日常口播、相机支架与反光镜提词场景，采用 Material Design 3 设计语言。

## 界面预览

![提词与设置界面展示](docs/images/ui_showcase.png)

![编辑页、多稿件库与键盘沉浸编辑展示](docs/images/editor_library_showcase.png)

## 核心特性

- **纯离线中文语音跟读**：内置 `Sherpa-onnx` 中文流式 Zipformer 语音识别 + 无声调模糊拼音局部对齐引擎，支持语速自适应、精准锚点与备用匀速三种模式；支持 **单行及跨行对称语音回跳（`[-64, +64]` 字）**、**12 字长上下文防重句误吸**与连续续读确认，同时采用约 1 秒录音环形缓冲与零迭代器分配滚动双行 DP，断网环境依然跟字顺滑；并已修复纯匀速模式下阿拉伯数字停滞问题。
- **多稿件库与沉浸编辑**：
  - 支持新建 / 切换 / 重命名 / 删除多篇稿件、关键词搜索、常用稿件置顶、`.txt` 直接导入为新稿件、原子化 JSON 持久化，以及单稿清空/覆盖后的一键「恢复备份」；
  - 编辑页采用等高单行工具条，**弹出输入法键盘时自动收起上下栏，顶部仅保留「稿件名 + 字数 + 完成」轻量条**，确保长文多行视野不受挤压。
- **防串行、防乱跳与高刷平滑滚屏**：
  - 自动请求设备当前分辨率最高刷新率（90/120/144Hz），帧同步阻尼平滑追赶；
  - 支持上方保留已读行数（0 / 1 / 2 行）、动态缩放居中左侧焦点条、暂停自由拖动、点击任意文字跳转，以及**窄屏自适应等权底部控制坞**（小屏手机按钮文字不裁切）。
- **实用拍摄与反光镜适配**：
  - **镜像显示**：支持 `正常 / 左右镜像 / 上下镜像`，仅镜像正文与焦点条，控制栏与设置面板保持正向可读；
  - **横屏方向锁定**：放进提词器支架或反光镜平放时防止重力意外翻转 180°；
  - **挖孔 / 刘海避让开关**：默认避让挖孔，无挖孔全面屏可关闭实现 100% 满屏显示；
  - **硬件防误触屏幕锁**：同时短按 `音量+` 与 `音量-` 一键锁定/解锁屏幕触控（底部浮层附带 0.8 秒「长按解锁」应急兜底）；单按 `音量+` 暂停/继续、`音量-` 回退一句。
- **排版与个性化**：
  - **横竖屏独立记忆**：字号（32~80 sp，支持 `A-/A+` 与双指捏合）与左右安全边距横竖屏独立保存，支持一键恢复默认排版；
  - **本地字体导入**：支持通过系统文件选择器导入本地 `.ttf` / `.otf` 字体并一键恢复系统默认；
  - **行距四档 & 字体粗细**：`1.2x / 1.4x / 1.6x / 1.8x`、常规/加粗，均配备弹簧滑块动效。
- **Material Design 3 Expressive 视觉与交互**：
  - 台词区恒为 OLED 纯黑 `#000000`，隐藏控制栏后零遮挡（双击屏幕或点击右下角淡透图标恢复），底部贴边 `2dp` 极细进度条可开关；
  - 6 款等宽等高 3×2 MD3 主题色（琥珀金 / 莫奈蓝 / 森林青 / 经典紫 / 珊瑚橙 / 三阶黑白明度「极简白」）；
  - `MD3-C`「叠色几何对话 · 暖琥珀」自适应矢量图标，完整支持 Android 13+ Material You 单色主题图标。

## 下载安装

前往 [Releases 页面](https://github.com/YukokuSuzuko/android-teleprompter/releases/latest) 下载最新的 `android-teleprompter-v1.4.1-arm64.apk`（已内置离线中文语音识别模型，安装即用，支持 Android 8.0+ / arm64-v8a 设备）。

- 已安装 `v1.2.1` 或 `v1.4` 正式签名版的用户可直接覆盖无损升级；若此前安装过本地 `Debug` 测试包或早期 `v1.2`，请先备份台词并卸载旧版后安装。

## 本地编译准备（离线模型未入库）

由于 `encoder.int8.onnx`（153 MB）超过 GitHub 单文件 100 MB 限制，模型文件与 `sherpa-onnx` AAR 已在 `.gitignore` 中排除。本地编译前请准备：

1. 将 `sherpa-onnx-2.0.1.aar` 放入 `app/libs/`
2. 将中文流式 Zipformer ONNX 模型文件（`encoder.int8.onnx`、`decoder.onnx`、`joiner.int8.onnx`，以及仓库内已通过 `.gitattributes` 锁定为 LF 换行的 `tokens.txt`）放入 `app/src/main/assets/asr_zh/`

```bash
./gradlew testDebugUnitTest assembleDebug
```

## 自动测试、签名与发布

- [Android CI](.github/workflows/android-ci.yml)：每次 PR、main 推送或手动运行时，校验并下载固定版本的 `sherpa-onnx` AAR，执行 `testDebugUnitTest` 和 `compileDebugKotlin`。**这不是包含语音模型的可安装 APK**；CI 不会上传或发布缺少模型的假安装包。
- [Build signed release APK](.github/workflows/signed-release.yml)：在 GitHub Actions 页面**手动触发**，下载并校验完整中文语音模型（3 个 ONNX 与标准 LF `tokens.txt` 的固定 SHA-256），使用**独立长期正式发布密钥**（自 `v1.2.1` 起长期复用，支持后续覆盖升级）完成测试、打包与 `apksigner` 验签，并拒绝 `CN=Android Debug` 证书。默认不上传公开 Artifact；仅手动勾选 `upload_public_apk` 时才会上传。
- [Publish signed release](.github/workflows/publish-release.yml)：在 GitHub 云端拉取已通过验证的签名 APK Artifact，二次核验 APK 与包内 `tokens.txt`（`18,626` 字节 LF）SHA-256 后直接发布到 GitHub Releases，全程无需本地下载再回传大文件。

### 配置手动签名构建

在 GitHub 仓库的 Actions secrets 中设置如下内容（不要提交进 Git，也不要放到 PR 或 Issue）：

| Secret | 含义 |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | **独立的正式 Android keystore 文件**，整文件 Base64 编码（不要使用 debug.keystore） |
| `ANDROID_STORE_PASSWORD` | keystore 密码 |
| `ANDROID_KEY_ALIAS` | keystore 中的正式签名别名 |
| `ANDROID_KEY_PASSWORD` | 签名密钥密码 |
| `MODEL_BUNDLE_URL` | 可信 HTTPS 地址，支持官方 `k2-fsa/sherpa-onnx` 的 `.tar.bz2` 模型归档（`sherpa-onnx-streaming-zipformer-zh-int8-2025-06-30.tar.bz2`），或自定义 `.tar.gz`（含 `encoder.int8.onnx`、`decoder.onnx`、`joiner.int8.onnx`） |
| `MODEL_BUNDLE_SHA256` | 上述归档文件的 SHA-256（64 位十六进制）；工作流还会进一步逐个校验解压后的 3 个 ONNX 与仓库内 `tokens.txt` 的固定 SHA-256，并拒绝 `CN=Android Debug` 证书签名的产物 |

`tokens.txt` 已在仓库中；`sherpa-onnx-2.0.1.aar` 从上游正式 Release 下载并核对 SHA-256。构建前的校验不通过就会停止，不会发布半成品。

本地打包正式版也需提供四个环境变量：`ANDROID_KEYSTORE_PATH`（keystore 的本地路径）、`ANDROID_STORE_PASSWORD`、`ANDROID_KEY_ALIAS`、`ANDROID_KEY_PASSWORD`。缺失任意变量时，`assembleRelease` 只会产生**未签名产物**，不能作为正式 APK 发布，绝不会自动使用 debug 密钥。

## 致谢与第三方开源组件

- [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (Apache-2.0，内含 MIT 许可的 ONNX Runtime) — 离线流式语音识别引擎
- [Jetpack Compose & Material 3](https://developer.android.com/compose) (Apache-2.0) — Android 声明式 UI 框架
- [pinyin4j 2.5.1](https://github.com/belerweb/pinyin4j) (Maven POM 声明 BSD；上游源码头声明 GPL-2.0-or-later，均与本项目 GPL-3.0 兼容) — 汉字转拼音工具
- 离线中文语音模型 `sherpa-onnx-streaming-zipformer-zh-int8-2025-06-30`：来源、固定 SHA-256 及数据集许可提示详见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)

完整版权声明与模型再分发说明请参阅 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。

## 开源协议

本项目基于 [GNU General Public License v3.0 (GPL-3.0)](LICENSE) 协议开源。

Copyright © 2026 **YukokuSuzuko**.
