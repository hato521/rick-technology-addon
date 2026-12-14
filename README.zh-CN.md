# Rick Technology Addon 简体中文

[English](README.md) · [下载](../../releases)

这是为 [zzydd 的 Rick Technology](https://github.com/zzydd/Rick-Technology-Mod) 制作的非官方附属，灵感来自《瑞克与莫蒂》。

- 绑定实体或玩家，选中后用下一次开门前往目标的当前位置。
- 已收费的门在双方均未发生实际穿越时关闭，可退回符合条件的电量或传送液。
- 普通坐标出口遇到遮挡时尝试上移，减少传送门嵌入地形的情况。
- 置顶路径点后用快捷键打开紧急门，满足条件的自由落体中可朝正下方开门自救。
- 安装对应版本的 Ping Wheel 后，可用方块或实体标点作为下一次开门的目标。
- 装配自动补液、虚空相位、跨维锚定等升级模块，探索平行宇宙。
- 用瑞克的绿枪或邪恶莫蒂的黄枪访问瑞城，探索不同穹顶并与居民交易。

当前提供 [Minecraft 1.20.1 Forge sync.3](../../releases/tag/v1.5.1beta5-forge-sync.3-no-voice) 和 [Minecraft 1.21.1 NeoForge sync.3](../../releases/tag/v1.5.1beta5-neoforge-sync.3-no-voice) 无语音预发行。两版均修复旅行者背包和大堆叠导致的远征返程问题。Forge 使用 Java 17，NeoForge 使用 Java 21。各发行页列出了所需的原作者本体 1.0.1 提交和构建方法。专用服与客户端安装同一套本体和附属，BTC 可选。

### 可选的 Ping Wheel 标点联动

- [1.20.1 Forge 下载](https://modrinth.com/mod/ping-wheel/version/OIvI752z) 使用 **Ping-Wheel-1.12.1-forge-1.20.1.jar**。
- [1.21.1 NeoForge 下载](https://modrinth.com/mod/ping-wheel/version/Ayj3A9qT) 使用 **Ping-Wheel-1.12.1-neoforge-1.21.1.jar**。

联机时客户端和服务端安装同一文件，默认在标点后 3 秒内以普通传送模式开门。

本体作者为 zzydd，附属作者为ハト，由 OpenAI Codex 协助。详见[瑞克科技非商业源码许可 1.0](LICENSE)及[第三方署名](THIRD_PARTY_NOTICES.txt)。

## Bug 反馈

请通过[邮件联系 yufeif765@gmail.com](mailto:yufeif765@gmail.com)，或在国内版[哔哩哔哩发送私信](https://bili2233.cn/B6XkjNz)。

请附以下任一组材料：

1. **复现视频、详细文字说明和模组列表**。模组列表请带上版本，整合包也可附名称和版本。
2. **完整启动日志和文字说明**。请附同一次运行的完整日志（通常是 `logs/latest.log`），覆盖启动到问题发生。若生成了崩溃报告，也请一并附上。联机问题可同时附客户端和服务端日志。

文字说明请写上复现步骤、预期与实际结果、出现频率，以及 Minecraft、Forge 或 NeoForge、本体和附属的版本。请注明问题发生在单人、局域网联机还是独立专服。发送前可遮盖日志中的令牌和私人服务器地址，并保留报错与堆栈。
