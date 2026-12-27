# Notch VS 古振兴

![Notch 与古振兴的模组模型展示](docs/duet-models.png)

*使用 26.2 版模组原有角色模型与贴图离线渲染，游戏内光照和视角会有所不同。*

一个关于 **Notch** 与 **古振兴** 的 Minecraft Java Edition 娱乐向恶搞模组，由 AI 辅助制作。

把两名角色放在 **8 格以内**，他们就会开始对唱。拉开距离，对唱停止。生存模式还可以用 13 个绿宝石分两步换到唱片。

> 本项目为非官方娱乐作品，与 Mojang Studios、Microsoft 及相关人物没有官方关联。

## 下载与安装

先确认启动器中的 **Minecraft 版本和加载器**，再下载对应行的一个 JAR。三个版本独立发布，模组版本号可以不同。

| Minecraft | 加载器 | Java | Fabric API | 模组版本 | 下载 |
| --- | --- | --- | --- | --- | --- |
| 1.20.1 | Forge 47.3.12 至 47.x | 17 | 无需安装 | 1.17.9 | [下载 JAR](https://github.com/abcdefg625911-max/notch-vs-/releases/download/1.20.1forge/Notch-VS-Gu-Forge-1.20.1.jar) · [发布页](https://github.com/abcdefg625911-max/notch-vs-/releases/tag/1.20.1forge) |
| 1.21.1 | Fabric Loader 0.16.14+ | 21+ | 0.116.6+ | 1.17.9 | [下载 JAR](https://github.com/abcdefg625911-max/notch-vs-/releases/download/1.21.1fabric/Notch-VS-Gu-Fabric-1.21.1.jar) · [发布页](https://github.com/abcdefg625911-max/notch-vs-/releases/tag/1.21.1fabric) |
| 26.2 | Fabric Loader 0.19.5+ | 25+ | 0.160.0+ | 1.17.6 | [下载 JAR](https://github.com/abcdefg625911-max/notch-vs-/releases/download/26.2fabric/Notch-VS-Gu.jar) · [发布页](https://github.com/abcdefg625911-max/notch-vs-/releases/tag/26.2fabric) |

- **Forge 1.20.1** 的附件为 `Notch-VS-Gu-Forge-1.20.1.jar`，仅适用于 1.20.1。
- **两个 Fabric 版本**都需要另装 [Fabric API](https://modrinth.com/mod/fabric-api/versions)。请选择与游戏版本匹配且满足上表要求的文件。1.21.1 版的附件为 `Notch-VS-Gu-Fabric-1.21.1.jar`，26.2 版为 `Notch-VS-Gu.jar`。
- 把模组和所需依赖放进对应实例的 `mods` 文件夹。更新时移出同一模组的旧版或重复文件。联机时，客户端和服务器都需安装匹配的版本和依赖。
- 在 [Releases](https://github.com/abcdefg625911-max/notch-vs-/releases) 页面手动下载时，请在 **Assets** 下选择 `.jar`。GitHub 自动生成的 Source code 压缩包只包含仓库文件。

## 怎么玩？

- 创造模式下，在刷怪蛋分类找到 **Notch 刷怪蛋**、**古振兴刷怪蛋**。
- 分别生成两名不同角色，距离在 **8 格以内**会触发对唱；分开后停止。
- 用唱片机播放 **Notch VS 古振兴 唱片**，无需把两个人物放在附近。
- 原版村庄有小概率生成其中一名角色。

### 生存模式怎么拿唱片？

| 步骤 | 找谁交易 | 交给对方 | 得到 |
| --- | --- | --- | --- |
| 1 | 古振兴 | 5 个绿宝石 | 「迷你世界代码」U 盘 |
| 2 | Notch | 上一步的 U 盘和 8 个绿宝石 | 对唱唱片 |

### 指令

```mcfunction
/notchvsgu
/give @s notchvsgu:notch_spawn_egg
/give @s notchvsgu:gu_zhenxing_spawn_egg
/give @s notchvsgu:mini_world_code
/give @s notchvsgu:music_disc_duet
```

## 其他说明

- 这是个人娱乐项目，部分内容由 AI 辅助制作。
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
