# Notch VS 古振兴

在 Minecraft Java 版里把 Notch 和古振兴放到 **8 格以内**，两人就会自动对唱。生存模式下可以用 13 个绿宝石分两步换到唱片，带回家用唱片机播放。

![Notch 和古振兴在村庄布景中面对面对唱](docs/live-duet.png)

*实机截图 · Minecraft 26.2 Fabric · 模组 1.17.6 · IterationT 3.2.0 光影。画面中的唱片机和音符盒用于布景，触发对唱只需两名角色靠近。*

> 本模组由 AI 辅助制作，属于非官方娱乐作品，与 Mojang Studios、Microsoft 及相关人物没有官方关联。

## 怎么让他们唱起来？

1. 进入创造模式，打开物品栏搜索 **Notch 刷怪蛋** 和 **古振兴刷怪蛋**，各拿一个。
2. 在平地上相隔两三格各生成一人，留出活动空间。必须是两个不同角色，无需右键。
3. 当两人相距超过 8 格，对唱会停止。让他们重新靠近即可恢复。

开启作弊或有指令权限时，也可以站在一片平地上，保持位置不动，逐行执行下面两条命令。它们会在你东西两侧各生成一名角色。

```mcfunction
/summon notchvsgu:notch ~1 ~ ~
/summon notchvsgu:gu_zhenxing ~-1 ~ ~
```

## 下载与安装

先确认启动器中的 **Minecraft 版本和加载器**，再下载对应行的一个 JAR。三个版本独立发布，模组版本号可以不同。

| Minecraft | 加载器 | Java | Fabric API | 模组版本 | 下载 |
| --- | --- | --- | --- | --- | --- |
| 1.20.1 | Forge 47.x（最低 47.3.12） | 17 | 无需安装 | 1.17.9 | [下载 JAR](https://github.com/abcdefg625911-max/notch-vs-/releases/download/1.20.1forge/Notch-VS-Gu-Forge-1.20.1.jar) · [发布页](https://github.com/abcdefg625911-max/notch-vs-/releases/tag/1.20.1forge) |
| 1.21.1 | Fabric Loader 0.16.14+ | 21+ | 0.116.6+ | 1.17.9 | [下载 JAR](https://github.com/abcdefg625911-max/notch-vs-/releases/download/1.21.1fabric/Notch-VS-Gu-Fabric-1.21.1.jar) · [发布页](https://github.com/abcdefg625911-max/notch-vs-/releases/tag/1.21.1fabric) |
| 26.2 | Fabric Loader 0.19.5+ | 25+ | 0.160.0+ | 1.17.6 | [下载 JAR](https://github.com/abcdefg625911-max/notch-vs-/releases/download/26.2fabric/Notch-VS-Gu.jar) · [发布页](https://github.com/abcdefg625911-max/notch-vs-/releases/tag/26.2fabric) |

- **Forge 1.20.1** 的附件为 `Notch-VS-Gu-Forge-1.20.1.jar`，仅适用于 1.20.1。
- **两个 Fabric 版本**都需要另装 [Fabric API](https://modrinth.com/mod/fabric-api/versions)。请选择与游戏版本匹配且满足上表要求的文件。1.21.1 版的附件为 `Notch-VS-Gu-Fabric-1.21.1.jar`，26.2 版为 `Notch-VS-Gu.jar`。
- 把模组和所需依赖放进对应实例的 `mods` 文件夹。更新时移出同一模组的旧版或重复文件。联机时，客户端和服务器都需安装匹配的版本和依赖。
- 在 [Releases](https://github.com/abcdefg625911-max/notch-vs-/releases) 页面手动下载时，请在 **Assets** 下选择 `.jar`。GitHub 自动生成的 Source code 压缩包只包含说明和图片等仓库文件。

## 生存模式怎么拿唱片？

原版村庄有小概率生成其中一名角色。找到目标后，靠近并松开潜行键，右键人物交易。也可以靠近目标输入 `/notchvsgu trade`，两人都在身边时请贴近想交易的那一位。

| 步骤 | 找谁交易 | 交给对方 | 得到 |
| --- | --- | --- | --- |
| 1 | 古振兴 | 5 个绿宝石 | 「迷你世界代码」U 盘 |
| 2 | Notch | 上一步的 U 盘和 8 个绿宝石 | 对唱唱片 |

把唱片放进唱片机即可独立播放，两名角色不必在场。

## 常见问题

- **输入 `/notchvsgu` 后没人出现**　这条指令只显示模组加载和交易提示。请用刷怪蛋或上面的两条 `/summon` 命令生成人物。
- **两人靠得很近却没声音**　先确认各生成了一名不同角色，再走近他们，检查主音量和「唱片机和音符盒」音量。
- **交易界面打不开**　退出旁观模式，靠近人物并松开潜行键。如果其他玩家正在交易，等对方关闭界面再试。联机时也要核对双方模组版本。
- **搜不到刷怪蛋**　确认启动的是放入 JAR 的游戏实例。Fabric 版还要检查 Fabric API 版本。

<details>
<summary>用指令获取刷怪蛋、U 盘和唱片</summary>

以下命令需要作弊或相应指令权限，逐行输入。

```mcfunction
/give @s notchvsgu:notch_spawn_egg
/give @s notchvsgu:gu_zhenxing_spawn_egg
/give @s notchvsgu:mini_world_code
/give @s notchvsgu:music_disc_duet
```

</details>

## 反馈与素材

- 本仓库当前主要用于**发布和提供安装说明**，不提供完整开发工程源码。
- 遇到问题可通过 [GitHub Issues](https://github.com/abcdefg625911-max/notch-vs-/issues) 反馈，请注明 Minecraft、加载器、依赖和模组版本。
- 有关第三方模型、贴图、音频与素材来源的注意事项，参见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 请勿因为本仓库公开，就假设其中所有素材都属于可自由转载、改编或商用的内容。

## 文件校验

[查看三个 JAR 的 SHA-256](SHA256SUMS.txt) · [查看 26.2 版更新记录](RELEASE_NOTES_v1.17.6.md)

在 Windows 下载目录打开 PowerShell，运行以下命令即可核对 26.2 版。其他版本请换成对应的文件名。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Notch-VS-Gu.jar
```
