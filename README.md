Nightreign Dance Mod (黑夜君临 开源舞蹈引擎与 MMD .vmd 导入器)

A 100% MIT-licensed, pure-native C++ humanoid dance animation engine, live MMD (.vmd) importer, and lightweight LAN/UDP multiplayer dance synchronizer for ELDEN RING NIGHTREIGN (tested on 1.03.3.0).

一款 100% MIT 协议纯粹开源 的《艾尔登法环：黑夜君临》原生 C++ 舞蹈动画引擎与 MMD（.vmd）动作实时导入工具：

零第三方版权资产：本仓库与 Release 包不包含任何第三方版权音乐、禁止二配的 MMD 动作或提取自其他游戏的专有动画，仅内置 2 套 100% 原创 MIT 协议程序化示例动作（DemoBounce 律动摇摆 / DemoWave 举手欢呼）用于开箱测试。
内置原生 C++ .vmd 解析器（支持一键导入）：游戏内长按 I 键打开菜单，点击 + 导入VMD（或直接将你本地下载的任意 MMD .vmd 动作与同名 .wav/.mp3 放入 custom_dances\ 文件夹），即可免重启实时播放！自动支持 MMD 腿部 IK（左足ＩＫ/右足ＩＫ）与 FK 腿部动作、自动校准 A-Pose→T-Pose 与防漂移。
全员共跳：按 P 键仅自己起舞；按 O 键让自己与周围 30 米内所有支持骨骼的人形敌人一起跳（再次按下恢复正常）。
自定义顺序与勾选：短按 I 键在已勾选启用的舞蹈中按顺序切换；长按 I 键打开滚动悬浮菜单，支持勾选 [✓] 启/禁、上下调整顺序，自动持久化到 GangnamDanceMod.ini。
轻量级联机状态同步：局域网 / ZeroTier / Radmin VPN / Tailscale 或公网直连 IP 下，装了本 Mod 的队友设置相同 SyncRoom= 后可实时看到彼此起舞（不 Hook 游戏网络，零掉线风险）。
Features / 特性
100% Clean Open-Source (MIT)：全部 C++ 代码与内置示例动作均为原创 MIT 授权，无任何第三方受限资产。
Vanilla-Safe & Save-Agnostic：不修改原版游戏文件或 regulation.bin，兼容基米包（NightreignModLauncher）、ME3 及 NR-PoseRetarget.dll。
Native MMD .vmd Loader：零外部依赖纯 C++ 实现，支持贝塞尔插值、双骨解析腿部 IK、FK 腿部自动识别、XZ 防位移漂移。
Zero COM / Media Foundation Boot Conflict：静态导入表仅含 KERNEL32、USER32、GDI32、WINMM、WS2_32，避免 Nahimic 等驱动引起的 DirectInput 闪退。
Installation / 安装方法
1. 基米包启动器（NightreignModLauncher）
在 Releases 页面下载 Dancemod.zip。
打开基米包启动器 → Mod 管理 → 点击 「导入 Mod」，直接选择该 .zip 压缩包。
在插件列表中勾选启用本 Mod，正常启动游戏即可。
2. 导入你自己的 MMD 动作与音乐
游戏内导入：长按 I 打开菜单 → 点击 + 导入VMD → 选择任意 .vmd（或 .gdan）文件，按提示选择配套 .wav / .mp3 即可立刻生效。
文件夹批量导入：将任意 .vmd（或 .gdan）和同名 .wav / .mp3 直接放进 GangnamDanceMod.dll 同目录的 custom_dances\ 文件夹，启动游戏自动加载。
Build from Source / 从源码编译

需要 Visual Studio 2022（安装 C++ 桌面开发工具链）：

bat
build.bat
License / 开源协议

本项目全部源码与内置程序化示例动作采用 MIT License 开源。用户自行通过 custom_dances/ 或 + 导入VMD 加载的第三方动作与音频文件请遵守各自原作者的授权协议。
