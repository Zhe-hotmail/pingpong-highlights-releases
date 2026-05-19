# 隐私政策 · Privacy Policy

**App**: 乒乓高光 · Pingpong Highlights  
**包名**: `com.pingpong.highlights`  
**更新日期**: 2026-05-19

---

## 中文

### 1. 我们收集什么

**默认情况下，本 App 完全不收集任何数据**。

App 在你的手机上本地完成视频录制、片段裁剪、缩略图生成、本地数据库存储。所有视频文件保存到你的系统相册（`DCIM/PingpongHighlights/`），缩略图和元数据存储在 App 私有目录。

### 2. 申请的系统权限

| 权限 | 用途 | 是否必需 |
|------|------|---------|
| 相机 (CAMERA) | 录制视频 | 必需 |
| 录音 (RECORD_AUDIO) | 录制视频中的环境音 | 必需 |
| 读取视频 (READ_MEDIA_VIDEO) | 在 App 内浏览已生成的精彩片段 | 必需 |
| 前台服务 (FOREGROUND_SERVICE) | 切到后台时维持录制不中断 | 必需 |
| 网络 (INTERNET) | 仅当用户手动配置服务器后才使用 | 仅上传功能用 |
| 网络状态 (ACCESS_NETWORK_STATE) | 上传前检测连接状态 | 仅上传功能用 |

### 3. 可选的上传功能

App 提供一个可选的"上传到服务器"功能。**仅当你在 Server Settings 中手动输入服务器 URL + 用户名密码后**，才会启用上传。启用后：

- 每生成一个精彩片段，会将其上传到**你配置的那台服务器**
- 传输内容：视频文件、触发时间戳、片段时长、可见性标记（公开/私有）
- 凭据保存：使用 Android Keystore 加密的 `EncryptedSharedPreferences`，**永不以明文写入磁盘**
- 传输方式：HTTPS（TLS 1.2+），使用系统标准证书校验
- 不配置 = 完全不上传，App 不发起任何网络请求

### 4. 第三方 SDK

**没有**。本 App 不集成任何分析、广告、推送、崩溃报告、A/B 测试等第三方 SDK。

### 5. 数据共享

本 App 不向任何第三方共享你的数据。

### 6. 联系开发者

如有疑问、Bug 报告、数据删除请求，请联系：

📧 <pingpong_highlights_2026@outlook.com>

---

## English

### 1. What we collect

**By default, this app collects nothing.**

All video recording, clip extraction, thumbnail generation, and local database storage happen on your device. Videos are saved to your system gallery (`DCIM/PingpongHighlights/`); thumbnails and metadata stay in app-private storage.

### 2. Requested permissions

| Permission | Purpose | Required |
|------------|---------|----------|
| CAMERA | Record video | Yes |
| RECORD_AUDIO | Capture environment audio with video | Yes |
| READ_MEDIA_VIDEO | Display saved clips inside the app | Yes |
| FOREGROUND_SERVICE | Keep recording when app is backgrounded | Yes |
| INTERNET | Only used when the user configures a remote server | Optional feature |
| ACCESS_NETWORK_STATE | Detect connectivity before upload | Optional feature |

### 3. Optional upload feature

The app has an optional "Upload to server" feature. **Only after you manually enter a server URL + username + password in Server Settings** does upload activate. When active:

- Each generated clip is uploaded to **the server you configured**
- Payload: video file, trigger timestamp, clip duration, visibility flag
- Credentials: encrypted via Android Keystore (`EncryptedSharedPreferences`); never written to disk in plaintext
- Transport: HTTPS with standard TLS certificate validation
- Without configuration, the app makes zero network calls

### 4. Third-party SDKs

**None.** No analytics, advertising, push notifications, crash reporting, or A/B testing SDKs are integrated.

### 5. Data sharing

We do not share your data with any third party.

### 6. Contact

Bug reports, data deletion requests, or questions:

📧 <pingpong_highlights_2026@outlook.com>
