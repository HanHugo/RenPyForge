# RenPyForge 已停止维护

**感谢你曾经使用、收藏、试用或给本项目提过反馈。**

RenPyForge 于 2026 年 10 月启动，目标是在 Android 手机上不依赖电脑完成 Ren'Py 项目的创建、编辑与 APK 构建。后来我的精力转向了同一方向上的另一个项目，这个仓库自 2026 年 10 月底起就没有再更新，功能、依赖和兼容性（引擎版本、Android 新系统适配、签名与安装问题）都不会再跟进。继续挂在这里，只会让后来的人浪费时间下载一个停更的包，这是我最不想看到的，所以决定正式收尾。

**仓库现状（请务必知悉）**

- 源码、分支、Issue 与 PR 处理已停止，仓库内容已清空，不再接受新 Issue、PR 与合并请求。
- 之前的版本 APK 是当时的产物，存在已知与未知问题，**没有安全更新**，且已从 Releases 移除，不建议再寻找旧包用于正式发布或长期使用的工程。
- 如果你需要继续维护或二次开发 RenPyForge，原代码曾以 MIT 许可发布，现有 fork 仍然有效，可按 MIT 条款自行保留、修改和使用；如需延续，请以你自己的 fork 为起点。

**现在做手机端 Ren'Py 制作/构建，可以用这些项目：**

| 项目 | 地址 | 说明 |
|---|---|---|
| **Ren-PyndIDE**（本人仍在维护） | https://github.com/HanHugo/Ren-PyndIDE | Android 端 Ren'Py IDE：编辑、真机预览调试、RAPT 打包 APK、内置 AI 助手、原生扩展与扩展市场（AGPL-3.0） |
| **RenStudio** | https://github.com/bgyLenfkrb/RenStudio-Releases | 手机端 Ren'Py 制作工具，采用端内 aapt2 / zipalign / apksig 打包路线（发布页提供 APK） |
| **RenPy Studio** | https://github.com/Resteus/renpy-studio | 另一款 Ren'Py 相关编辑器/工具，按它的仓库说明使用 |

**迁移提示**

- 如果你之前在 RenPyForge 里创建过项目，项目本身是标准的 Ren'Py 工程目录（`game/` 下是 `.rpy` 脚本与素材），用任意 Ren'Py 编辑器或官方 SDK 打开即可，不会被锁死。
- 选择替代工具时，建议先看各项目 README 中的功能范围、许可与更新状态，再决定用哪一个。

**致歉**

对不起，没能把 RenPyForge 做到最后一版再停。给曾经信任它的你带来不便，我表示歉意。也谢谢一路提过建议、报过 bug、发过 PR 的所有人；你们的反馈让这个项目在被放弃前仍然完整地跑通过一次整条构建链。如果未来精力允许，我会把经验继续用在 Ren-PyndIDE 上，而不是留下一个没人管的仓库。

—— HanHugo
