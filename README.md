# 乒乓高光 · Pingpong Highlights

> 用手机录乒乓球视频，按一个键自动剪出精彩片段。

[English version below](#english) · [隐私政策 PRIVACY.md](./PRIVACY.md) · [📧 联系开发者](mailto:pingpong_highlights_2026@outlook.com)

---

## 📦 下载安装

| 渠道 | 链接 |
|------|------|
| **最新版 (Releases)** | <https://github.com/Zhe-hotmail/pingpong-highlights-releases/releases/latest> |
| **直接下载 APK** | 进 Releases 页面 → 点 `pingpong-highlights-vX.Y.Z.apk` |
| **手机扫码** | 见下方二维码 |

<p align="center">
  <img src="./qr-download.png" alt="扫码进入下载页" width="220">
  <br>
  <em>手机扫码 → 进入下载页 → 点 APK 下载</em>
</p>

### 安装步骤

1. 用手机浏览器打开链接（或扫码），下载 APK
2. 点开下载好的 APK 文件
3. **小米 / HyperOS / 红米用户**：会弹出"应用未通过小米应用商店审核"提示——这是因为本 App 不通过商店分发（个人开发者目前无法上架小米）。点 **"继续安装"** 即可。如系统拦截更严，去 **设置 → 隐私保护 → 特殊权限 → 安装未知应用** 给浏览器开启
4. **华为 / vivo / OPPO 用户**：流程类似，按提示开启"未知来源应用"权限
5. 安装完成，桌面找到 **乒乓高光** 图标启动

---

## 🎯 做什么用的？

把手机用三脚架架在球台旁，后置摄像头对准球桌，开始录制。打球时按下蓝牙遥控按钮（或屏幕按钮），App 会从录制缓冲中**自动剪出按下前的 15-30 秒**——刚刚那个神球完整保留下来。

剪好的视频会保存到系统相册的 `DCIM/PingpongHighlights/` 目录，相册 App 直接可看可分享。

### ✨ 主要功能

- ⚡ **回溯式裁剪 (Pre-trigger Capture)**  
  App 一直在后台 ring buffer 录制，按键时**截取按键前的画面**，不会错过精彩瞬间。

- 🎮 **蓝牙单键 + 屏幕双键双重触发**  
  蓝牙：单击 = 短片，双击 = 长片；屏幕：两个独立按钮（GOOD SHOT / GREAT RALLY）。

- ⏱️ **片段时长可自定义**  
  默认短片 18 秒、长片 30 秒，进 App 内 **Duration 设置**可调（短片范围 ~10-30s，长片 ~20-60s）。无论改成多长，"按下前的画面"都会完整保留。

- 📁 **两种录制模式**
  - **Clip Only（默认）**: 后台滚动覆盖，只保留你按键剪出的片段，存储占用恒定 ~200MB
  - **Keep Recording**: 同时保存**完整原始录像** + 标记的精彩片段，事后可剪辑/复盘；占用 3-5 GB/小时

- 💾 **完全本地处理**  
  录制、识别、剪辑全部在手机本地完成，零网络依赖，零上传（除非主动开启上传）。

- ☁️ **配置专属服务器（可选）**  
  支持把剪好的片段**自动上传到你自己的服务器**，方便和队友共享或异地访问。  
  配置入口：主界面 → ⚙️ Server → 填 URL + 凭据。凭据用 Android Keystore 加密本地保存。

- 🔋 **录制时屏幕自动变暗**省电，蓝牙遥控仍正常工作；触摸屏幕先唤醒再操作（防误触）。

- 🎬 **基于 FFmpeg**: 1 秒关键帧间隔，裁剪精度 ±1 秒；H.264 + AAC 编码，相册 App 直接可放。

---

## 🎮 推荐配件：蓝牙拍照遥控器（可选）

App 内置两个屏幕按钮（GOOD SHOT / GREAT RALLY）可触发裁剪，**但打球时手够不着手机**。配一个便宜的蓝牙拍照遥控器效果好得多。

| 渠道 | 价格区间 |
|------|---------|
| 拼多多 | **¥5-15**（最便宜） |
| 淘宝 / 京东 | ¥10-30 |

搜关键词 **「蓝牙拍照遥控器」** 或 **「蓝牙自拍器」**。绝大部分能向手机发送**音量键**的型号都适配，无需挑特定品牌。

### 配对方法

1. 长按遥控器开机键，进入蓝牙配对模式（多数型号 LED 会闪烁）
2. 手机 **设置 → 蓝牙** 搜索新设备，看到类似 `AB Shutter3` / `BK01` 等名字的设备就是它
3. 点配对
4. 配对后，按一下遥控器，手机音量条会弹出（说明键值送达），即可在 App 内使用

---

## ☁️ 进阶功能：上传到服务器（可选）

App 支持把录好的精彩片段自动上传到远程服务器，方便与队友共享、远程回看。**默认完全本地，不联网**。

两种使用方式：

| 方式 | 适合谁 | 怎么获得 |
|------|--------|---------|
| **共享演示服务器** | 想试用、不想折腾运维 | 邀请制，联系开发者申请账号 |
| **自建专属服务器** | 想要数据完全在自己手里 | 联系开发者讨论部署方案（Python 后端） |

📧 申请 / 咨询：<pingpong_highlights_2026@outlook.com>（备注"乒乓高光"）

配置入口：App 主界面 → ⚙️ Server → 填 URL + 用户名密码。凭据使用 Android Keystore 加密保存于本地，传输强制 HTTPS。

---

## 🔒 安全与隐私

- ✅ 视频默认**仅保存在你手机本地**，不上传
- ✅ 上传功能为完全可选，凭据本地加密存储
- ✅ 网络传输强制 TLS，标准证书校验
- ✅ APK 通过 v2 签名（RSA 4096-bit），可验证开发者一致性
- ✅ 无任何第三方分析 / 广告 / 推送 SDK

详见 [PRIVACY.md](./PRIVACY.md)。

---

## 🐛 反馈与建议

- 📧 邮箱: <pingpong_highlights_2026@outlook.com>
- 🐞 [Issues](https://github.com/Zhe-hotmail/pingpong-highlights-releases/issues)（欢迎提 Bug 或功能建议）

反馈请说明：
- 手机型号 + 系统版本（如 Xiaomi 14, HyperOS 1.0）
- App 版本（主界面右下角）
- 重现步骤 + 现象

---

## 📜 版本历史

完整变更见 [Releases](https://github.com/Zhe-hotmail/pingpong-highlights-releases/releases) 页面。

---

<a name="english"></a>

## English

**Pingpong Highlights** — Record ping-pong matches, capture brilliant rallies with one tap.

Mount your phone on a tripod with the rear camera facing the table. While playing, press the Bluetooth remote (recommended) or on-screen button — the app automatically clips the past 15–30 seconds into your photo gallery (`DCIM/PingpongHighlights/`).

- **100% local** by default. No upload, no tracking, no third-party SDKs.
- **Optional upload** to a self-hosted portal (invitation only — email to request).
- **Bluetooth shutter remote**: any cheap volume-key model works (¥5–15 on Pinduoduo).
- **Two clip lengths**: single click = short (~18s), double click = long (~30s).
- Requires Android 8.0 (API 26) or above. arm64-v8a only.

Download the latest APK from [Releases](https://github.com/Zhe-hotmail/pingpong-highlights-releases/releases/latest).

For bug reports, contact <pingpong_highlights_2026@outlook.com>.
