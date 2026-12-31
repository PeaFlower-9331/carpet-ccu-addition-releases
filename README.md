# Carpet CCU Addition — 发布仓库

这里存放 [Carpet CCU Addition](https://github.com/PeaFlower-9331/carpet-ccu-addition) 的构建产物（jar）。
源码、规则文档与 issue 都在主仓库。

> [!WARNING]
> 本模组仍处于开发状态，部分功能会修改存档内容（载具、区块加载票、方块复原、假人配置等）。
> 使用前请务必备份存档，并先在测试世界中验证。

## v0.2.4-beta.1 测试版

本分支提供两个测试构建。请保留 Fabric Loader 和 Carpet，只安装与 Minecraft 版本匹配的一个 JAR。**从 0.2.3 升级前，请先备份存档，并查看下方的记录迁移和 OneBot 令牌更换步骤。**

| Minecraft | 测试构建 | SHA-256 |
| --- | --- | --- |
| 1.21.10 | [下载 JAR](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/raw/refs/heads/beta/v0.2.4-beta.1/carpet-ccu-addition-0.2.4-beta.1-mc1.21.10.jar) | `3d6450e49c6a6dec1a34420aa7c8178f14311a6cdc95768644097df870236ce3` |
| 1.21.11 | [下载 JAR](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/raw/refs/heads/beta/v0.2.4-beta.1/carpet-ccu-addition-0.2.4-beta.1-mc1.21.11.jar) | `616638276350a14669a6ea393cc5905fb035b43f06a5395e8bdf9c76dcc9148f` |

### 从 0.2.3 升级

1. 停服后备份存档、旧模组和 `config/carpet-ccu-addition/`。先在存档副本上验证。用对应版本的 JAR 替换旧版 CCU。
2. 如果用过透明试炼方块或矿车加载器，检查旧配置目录内的 `nightmarish-blocks.json` 和 `minecart-anchors.json`。确认所属世界后，将对应文件复制到 `<存档根目录>/data/carpet-ccu-addition/`。如果新位置已有同名文件，需要先核对并合并记录。旧文件可能混有多个世界的记录，无法判断归属时先保留原文件，避免将记录放进其他存档。新版不会自动导入。
3. 如果配置过 OneBot，请作废旧令牌，从存档的 `carpet.conf` 删除旧 `oneBotWsToken` 配置。将新令牌写入服务端环境变量 `CCU_ONEBOT_TOKEN`，或仅服务端可读的 `config/carpet-ccu-addition/onebot-token.txt` 单行文件。环境变量优先。同步修改 OneBot 客户端的 Bearer 令牌。缺少令牌时不会监听。修改文件后执行 `/reload`，修改环境变量后重启进程。
4. 进入测试世界，核对已记录的方块和矿车位置。若装有 TIS 或 GCA，分别检查普通召唤保持下车、rejoin 与驻留恢复骑乘。回退时应同时还原旧模组及配套备份，避免混用两个版本的坐标记录。

### 变更

- 方块记录按存档保存，复原失败后保留原始记录供重试。矿车续票与新车扫描分开，车移除后停止续票。
- 同名假人预加载期间不重复创建。仅在 TIS 重新上线或 GCA 驻留时登记载具恢复。修复进度、静音过期和重复下发命令树。
- 批量动作修复编号溢出和失败误报，返回成功数并显示首个失败原因。
- OneBot 令牌不再作为 Carpet 规则同步。连接测试消息和后续待办只走对应连接。失败回包不再记为成功，多连接时没有指定目标的调用会返回错误。

### 验证

两个版本分别通过 8 个 JUnit 测试和 26 项隔离检查。开发服均已初始化并注册 18 条规则，随后停在 Minecraft 的 EULA 提示。未进入真实存档，未连接真实 QQ 群，未在安装 TIS、GCA、Carpet Org 的完整模组环境中联调。

## 下载

| 渠道 | 版本格式 | 说明 |
| --- | --- | --- |
| 正式版 | `X.Y.Z` | 稳定版本，建议使用；主仓库 Releases 也只显示这一档 |
| 预览版 | `X.Y.Z-rc.N` | 发布候选，可能改行为 |
| 测试版 | `X.Y.Z-beta.N` | 测试构建，可能改行为 |

- 每个版本提供对应 Minecraft 版本的 jar，文件名里的 `mc1.21.11` / `mc1.21.10` 表示适用版本；
  历史版本都只有 1.21.11 构建。
- 正式版会同时发布到[主仓库的 Releases](https://github.com/PeaFlower-9331/carpet-ccu-addition/releases)；
  测试版与预览版只在主仓库打 tag，Release 与 jar 都在本仓库。
- Release 页面里的 “Source code” 是本仓库的快照，源码请看[主仓库](https://github.com/PeaFlower-9331/carpet-ccu-addition)。

## 全部版本

> GitHub 的 Release 列表按日期 + tag 名排序（同一天内比较 tag 名），历史 beta 的顺序可能看起来乱；这里按版本从新到旧列一份索引。

| 版本 | 渠道 | 附件 | 发布页 |
| --- | --- | --- | --- |
| `v0.2.0-beta.1` | 测试版 | carpet-ccu-addition-0.2.0-beta.1-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.2.0-beta.1) |
| `v0.1.1-beta.1` | 测试版 | carpet-ccu-addition-0.1.1-beta.1-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.1-beta.1) |
| `v0.1.0` | 正式版 | carpet-ccu-addition-0.1.0-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0) |
| `v0.1.0-beta14` | 测试版 | carpet-ccu-addition-0.1.0-beta14-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta14) |
| `v0.1.0-beta13` | 测试版 | carpet-ccu-addition-0.1.0-beta13-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta13) |
| `v0.1.0-beta12` | 测试版 | carpet-ccu-addition-0.1.0-beta12-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta12) |
| `v0.1.0-beta11` | 测试版 | carpet-ccu-addition-0.1.0-beta11-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta11) |
| `v0.1.0-beta10` | 测试版 | carpet-ccu-addition-0.1.0-beta10-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta10) |
| `v0.1.0-beta9` | 测试版 | carpet-ccu-addition-0.1.0-beta9-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta9) |
| `v0.1.0-beta8` | 测试版 | carpet-ccu-addition-0.1.0-beta8-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta8) |
| `v0.1.0-beta7` | 测试版 | carpet-ccu-addition-0.1.0-beta7-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta7) |
| `v0.1.0-beta6` | 测试版 | carpet-ccu-addition-0.1.0-beta6-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta6) |
| `v0.1.0-beta5` | 测试版 | carpet-ccu-addition-0.1.0-beta5-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta5) |
| `v0.1.0-beta4` | 测试版 | carpet-ccu-addition-0.1.0-beta4-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta4) |
| `v0.1.0-beta3` | 测试版 | carpet-ccu-addition-0.1.0-beta3-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta3) |
| `v0.1.0-beta2` | 测试版 | carpet-ccu-addition-0.1.0-beta2-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta2) |
| `v0.1.0-beta1` | 测试版 | carpet-ccu-addition-0.1.0-beta1-mc1.21.11.jar | [下载](https://github.com/PeaFlower-9331/carpet-ccu-addition-releases/releases/tag/v0.1.0-beta1) |

## 安装

把 `carpet-ccu-addition-<版本>-mc<MC版本>.jar` 放进服务器的 `mods/` 文件夹
（需要 Fabric Loader 与 [Carpet Mod](https://github.com/gnembon/fabric-carpet)）。

## 许可

MIT，见[主仓库的 LICENSE](https://github.com/PeaFlower-9331/carpet-ccu-addition/blob/main/LICENSE)。
