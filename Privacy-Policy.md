<div align="center">

# Gimi Privacy Policy / 隐私政策

**Effective date: November 7, 2026 · 生效日期：2026 年 11 月 7 日**

</div>

---

## English

Gimi is an open-source (Apache License 2.0), local-first AI assistant for Android. This policy explains, by data category, how Gimi (the "app") handles data. In one sentence: **the developer runs no servers, collects no user data, and never sees your conversations.** The app itself sends data nowhere; the only data that ever leaves your device is what you knowingly send to third-party services you have chosen to configure.

### Summary

- **We collect nothing.** No analytics, telemetry, crash reporting, ads, tracking SDKs, or accounts.
- **Your data stays on your device.** Conversations, memories, settings, and API keys live in the app's private local storage; uninstalling removes all of it.
- **Third parties only, by your choice.** When you configure a model provider or other service, the data needed to serve your request is sent directly from your device to that provider. The developer is never in the loop.
- **All permissions and tools are opt-in**, enabled by you one by one, and revocable at any time.

### 1. Data we collect

None. Gimi has no accounts, no sign-up, no analytics or usage tracking, no crash reporting, no advertising or tracking SDKs, and the developer operates no server capable of receiving your data. We do not know who you are, and we could not see your data even if we wanted to.

### 2. Data stored on your device

The following data is stored locally in the app's private storage and is never sent to the developer:

- **Conversations**: chat content, messages, and attachments, in a local database on your device.
- **Memory data**: personal memory and the associated vector embeddings, computed entirely on-device.
- **Settings and service configurations**: including the API keys you enter, which are encrypted with the Android Keystore before being stored.
- **Working files and folders**: accessed only inside folders you have explicitly authorized, plus attachments you add to conversations.

Uninstalling the app or clearing its data deletes all of the above. If your system's cloud backup is enabled, app data may be backed up by Android's standard backup mechanism, governed by your device settings — not by us.

### 3. Data sent to third-party services

Gimi sends nothing anywhere on its own. As a bring-your-own-key assistant, data flows only **when and where you configure it** — always directly from your device to the provider, never through the developer:

| You configure / use | What is sent | When |
|---|---|---|
| A model service (OpenAI, Anthropic, Gemini, DeepSeek, Moonshot, Zhipu, MiniMax, MiMo, or any OpenAI-/Anthropic-compatible endpoint) | Conversation content, images or files you send, tool results | When you send a message or invoke a tool |
| Speech recognition / synthesis services | Recorded audio or the text to be spoken | When you use voice input or play spoken replies |
| MCP servers and installed plugins | The data those tools need to run | When you invoke the corresponding tools |
| GitHub (api.github.com and Releases) | Update-check and APK-download requests only — no personal data | When you check for or install app updates |

Each provider's handling of your data is governed by **its own privacy policy**, which is outside this project's control. Configure only services you trust; you can remove any configuration or revoke any permission at any time.

### 4. Permissions

All permissions are optional and enabled by you, one by one, in the app's permission management page:

| Permission | Purpose |
|---|---|
| Microphone | Voice input |
| Calendar (read / write) | Let the assistant view and create calendar events |
| Precise / approximate location | Let the assistant get your current location |
| Photos / video / audio | Search and play media, read media you share into chat |
| Notifications | Update notices and foreground-service notifications; notification listener for cross-app media control |
| Modify system settings | Adjust brightness, volume, screen timeout, and similar |
| Alarms | Set alarms and timers |
| Usage stats | Read recently used apps when generating recommendations |
| Install packages | Download and install app updates in-app |

Tool results (calendar events, location coordinates, media information, file search results, and so on) become part of the conversation context and are sent to the model service you configured. You can disable any tool or revoke any permission at any time.

### 5. Open source and modified builds

This policy applies only to versions built or published from this repository ([github.com/pony-huang/Gimi](https://github.com/pony-huang/Gimi)). Third-party forks, modified builds, and distributions from other sources are not covered by this policy — check with whoever publishes them.

### 6. Disclaimer

Gimi is provided "as is" under the Apache License 2.0, without warranty of any kind, express or implied. To the maximum extent permitted by applicable law, **the developer shall not be liable for any direct or indirect damages arising from the use of, or inability to use, the app**, including but not limited to data loss, privacy leaks, the conduct or billing of third-party services, or misuse of modified builds. You decide which services to configure and what content to send, and you are responsible for that choice.

### 7. Changes to this policy

Updates to this policy will be published on this wiki page and take effect upon publication.

### 8. Contact

Questions? Open a GitHub issue: <https://github.com/pony-huang/Gimi/issues>

---

## 简体中文

Gimi 是一款开源（Apache License 2.0）、本地优先的 Android AI 助手。本政策按数据类别说明 Gimi（下称"本应用"）如何处理数据。一句话概括：**开发者不运营任何服务器、不收集任何用户数据，也永远看不到你的对话内容。** 本应用自身不向任何地方发送数据；唯一会离开你设备的数据，是你主动配置并使用第三方服务时、由你的设备直接发往该服务的内容。

### 摘要

- **我们不收集任何数据。** 没有统计埋点、遥测、崩溃上报、广告、追踪 SDK，也没有账号体系。
- **你的数据只留在你的设备上。** 对话、记忆、设置和 API Key 都保存在应用私有本地存储中；卸载即全部删除。
- **第三方仅在经你选择时参与。** 当你配置大模型服务或其他服务后，服务请求所需的数据由你的设备直接发往该服务商，开发者不在链路中。
- **所有权限与工具均为可选**，由你逐项开启，且可随时撤销。

### 一、我们收集的数据

没有。Gimi 不要求注册账号，没有统计埋点或行为追踪，没有崩溃上报，没有广告或追踪 SDK；开发者也不运营任何能够接收你数据的服务端。我们不知道你是谁，即使想看你的数据也做不到。

### 二、存储在你设备上的数据

以下数据保存在应用私有本地存储中，绝不会发往开发者：

- **对话记录**：聊天内容、消息与附件，保存在设备的本地数据库中。
- **记忆数据**：个人记忆及其向量数据，向量化完全在设备本地完成。
- **设置与服务配置**：包括你填写的 API Key，写入前使用 Android Keystore 加密。
- **工作文件与文件夹**：仅在你明确授权的文件夹内访问，以及你添加到会话中的附件。

卸载应用或清除应用数据即可删除上述全部内容。若你开启了系统云备份，应用数据会按 Android 标准备份机制随设备备份，这由你的系统设置决定，与本项目无关。

### 三、发往第三方服务的数据

本应用自身不产生任何上传。作为"自带 Key"的 AI 助手，数据仅在**你配置的范围与场景内**流动——始终由你的设备直接发往服务商，不经过开发者：

| 你配置 / 使用的服务 | 发送的内容 | 何时发生 |
|---|---|---|
| 大模型服务（OpenAI、Anthropic、Gemini、DeepSeek、Moonshot、智谱、MiniMax、MiMo，或任何 OpenAI / Anthropic 兼容端点） | 对话内容、你发送的图片或文件、工具执行结果 | 你发送消息或调用工具时 |
| 语音识别 / 语音合成服务 | 录制的音频，或待合成的文本 | 你使用语音输入 / 播放语音回复时 |
| MCP 服务器与已安装的插件 | 这些工具运行所需的数据 | 你调用相应工具时 |
| GitHub（api.github.com 与 Releases） | 仅版本检查与安装包下载请求，不涉及个人数据 | 你在应用内检查或安装更新时 |

各服务商如何处理你的数据，由**其自身的隐私政策**决定，与本项目无关。请只配置你信任的服务；你可以随时删除任一配置或撤销任一权限。

### 四、权限说明

所有权限均为可选，由你在应用的权限管理页面中逐项开启：

| 权限 | 用途 |
|---|---|
| 麦克风 | 语音输入 |
| 日历（读 / 写） | 助手查看、创建日历事件 |
| 精确 / 大致位置 | 助手获取当前位置 |
| 照片 / 视频 / 音频 | 搜索与播放媒体、读取你分享进聊天的媒体 |
| 通知 | 更新提醒、语音服务前台通知；通知监听用于跨应用控制媒体播放 |
| 修改系统设置 | 调节亮度、音量、息屏时间等 |
| 闹钟提醒 | 设置闹钟、计时器 |
| 应用使用情况 | 生成推荐时读取最近使用的应用 |
| 安装应用包 | 应用内下载并安装更新 |

工具的执行结果（如日历事件、位置坐标、媒体信息、文件搜索结果等）会作为对话上下文，发往你配置的大模型服务。你可以随时关闭对应工具或撤销权限。

### 五、开源与修改版声明

本政策仅适用于从本仓库（[github.com/pony-huang/Gimi](https://github.com/pony-huang/Gimi)）构建或发布的版本。第三方 Fork、修改版或其他来源的分发不适用本政策，请向其发布者确认数据处理方式。

### 六、免责声明

Gimi 依据 Apache License 2.0 按"现状"提供，不附带任何明示或暗示的担保。在适用法律允许的最大范围内，**开发者不对因使用或无法使用本应用而产生的任何直接或间接损失承担责任**，包括但不限于：数据丢失、隐私泄露、第三方服务的行为或计费、修改版应用的滥用等。你自行决定配置哪些服务、发送哪些内容，并对此负责。

### 七、政策变更

本政策如有更新，将发布于本 wiki 页面并自发布起生效。

### 八、联系方式

如有疑问，请提交 GitHub Issue：<https://github.com/pony-huang/Gimi/issues>
