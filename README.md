# RickLou Paint

A streamlined, deeply customized build of the open-source [Fossify Paint](https://github.com/FossifyOrg/Paint), with the donation and tamper-detection popups removed and a simplified About page. Package `com.ricklou.paint`; the single APK bundles arm64-v8a, armeabi-v7a and x86_64 and targets Android 16 (API 36).

---

## English

### Highlights

- A simple drawing and doodling tool with brushes, colors and an easy-to-use canvas.
- No ads, no purchase prompts and no "modded version" warning.
- The About page keeps only Privacy Policy, Third-party licenses and the version.
- "More Fossify apps" and the "apply theme to all Fossify apps" switch are removed.

### Differences from the official build

- Package name `com.ricklou.paint` (official `org.fossify.paint`), so it can be installed alongside the original.
- Signature/anti-tamper detection and the random fake-version dialog are disabled.
- Donation and ThankYou purchase popups are removed.
- The code `namespace` stays `org.fossify.paint`; only the `applicationId` changes, so in-APK class paths remain `org.fossify.paint.*`.
- A locally patched [Fossify Commons](source/fossify-commons) is wired in through `includeBuild`, replacing the Maven `org.fossify:commons` dependency.

### Download (v1.4.0 / versionCode 7)

The pre-built APK is in the [`bins/`](bins) folder.

| File | Size | MD5 |
|---|---|---|
| `Paint.apk` | ~7.6 MB | `8da62f40ef36ed042468647455cb1e40` |

### Build from source

Requirements: JDK 17, Android SDK Platform 36 with build-tools 36.0.0. The Gradle wrapper downloads Gradle and AGP automatically.

```bash
cd source/Paint
export JAVA_HOME=/path/to/jdk-17
export ANDROID_HOME=/path/to/android-sdk
./gradlew :app:assembleFossRelease --no-daemon --console=plain
```

No keystore is shipped in this repository. To sign a release, set the following environment variables; otherwise the build is produced unsigned:

```bash
export SIGNING_STORE_FILE=/path/to/your.keystore
export SIGNING_STORE_PASSWORD=your_store_password
export SIGNING_KEY_ALIAS=your_key_alias
export SIGNING_KEY_PASSWORD=your_key_password
```

### Repository layout

```
paint/
├── README.md          # This document
├── LICENSE            # GNU GPL v3.0
├── bins/              # Pre-built APK
└── source/
    ├── Paint/         # Application module
    └── fossify-commons/  # Patched shared library
```

---

## 简体中文

### 亮点

- 简单的绘画与涂鸦工具，提供画笔、颜色与易用的画布。
- 无广告、无购买提示、无「修改版本」警告。
- 关于页仅保留隐私政策、第三方许可与版本。
- 移除「更多 Fossify 应用」与「将主题应用于所有 Fossify 应用」开关。

### 与官方版差异

- 包名 `com.ricklou.paint`（官方 `org.fossify.paint`），可与原版共存安装。
- 关闭签名/反修改检测与随机假版本对话框。
- 移除捐赠与 ThankYou 购买弹窗。
- 代码 `namespace` 保持 `org.fossify.paint`，仅改 `applicationId`，包内类路径仍为 `org.fossify.paint.*`。
- 通过 `includeBuild` 接入本地修改版 [Fossify Commons](source/fossify-commons)，替换 Maven 的 `org.fossify:commons` 依赖。

### 下载（v1.4.0 / versionCode 7）

预编译 APK 位于 [`bins/`](bins) 目录。

| 文件 | 大小 | MD5 |
|---|---|---|
| `Paint.apk` | 约 7.6 MB | `8da62f40ef36ed042468647455cb1e40` |

### 从源码构建

环境要求：JDK 17、Android SDK Platform 36 与 build-tools 36.0.0，Gradle 与 AGP 由 wrapper 自动下载。

```bash
cd source/Paint
export JAVA_HOME=/你的/jdk-17/路径
export ANDROID_HOME=/你的/android-sdk/路径
./gradlew :app:assembleFossRelease --no-daemon --console=plain
```

本仓库不包含任何签名密钥。如需签名发布，请设置以下环境变量，否则构建出未签名包：

```bash
export SIGNING_STORE_FILE=/你的/keystore/路径
export SIGNING_STORE_PASSWORD=你的仓库密码
export SIGNING_KEY_ALIAS=你的密钥别名
export SIGNING_KEY_PASSWORD=你的密钥密码
```

### 目录结构

```
paint/
├── README.md          # 本文档
├── LICENSE            # GNU GPL v3.0
├── bins/              # 预编译 APK
└── source/
    ├── Paint/         # 应用模块
    └── fossify-commons/  # 修改版共享库
```

---

## 繁體中文

### 亮點

- 簡單的繪圖與塗鴉工具，提供畫筆、顏色與易用的畫布。
- 無廣告、無購買提示、無「修改版本」警告。
- 關於頁僅保留隱私權政策、第三方授權與版本。
- 移除「更多 Fossify 應用」與「將主題套用至所有 Fossify 應用」開關。

### 與官方版差異

- 包名 `com.ricklou.paint`（官方 `org.fossify.paint`），可與原版共存安裝。
- 關閉簽章/反修改偵測與隨機假版本對話框。
- 移除捐贈與 ThankYou 購買彈窗。
- 程式碼 `namespace` 保持 `org.fossify.paint`，僅改 `applicationId`，包內類別路徑仍為 `org.fossify.paint.*`。
- 透過 `includeBuild` 接駁本地修改版 [Fossify Commons](source/fossify-commons)，取代 Maven 的 `org.fossify:commons` 依賴。

### 下載（v1.4.0 / versionCode 7）

預編譯 APK 位於 [`bins/`](bins) 目錄。

| 檔案 | 大小 | MD5 |
|---|---|---|
| `Paint.apk` | 約 7.6 MB | `8da62f40ef36ed042468647455cb1e40` |

### 從原始碼建置

環境需求：JDK 17、Android SDK Platform 36 與 build-tools 36.0.0，Gradle 與 AGP 由 wrapper 自動下載。

```bash
cd source/Paint
export JAVA_HOME=/你的/jdk-17/路徑
export ANDROID_HOME=/你的/android-sdk/路徑
./gradlew :app:assembleFossRelease --no-daemon --console=plain
```

本倉庫不包含任何簽章金鑰。如需簽章發布，請設定以下環境變數，否則建置出未簽名包：

```bash
export SIGNING_STORE_FILE=/你的/keystore/路徑
export SIGNING_STORE_PASSWORD=你的倉庫密碼
export SIGNING_KEY_ALIAS=你的金鑰別名
export SIGNING_KEY_PASSWORD=你的金鑰密碼
```

### 目錄結構

```
paint/
├── README.md          # 本文件
├── LICENSE            # GNU GPL v3.0
├── bins/              # 預編譯 APK
└── source/
    ├── Paint/         # 應用模組
    └── fossify-commons/  # 修改版共享函式庫
```

---

## License

Licensed under the GNU General Public License v3.0, based on [Fossify Paint](https://github.com/FossifyOrg/Paint). See the [LICENSE](LICENSE) file for the full text.

---

## Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
