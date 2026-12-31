Nightreign Dance Mod (黑夜君临 多舞蹈动作 Mod v1.4.0 · 17 套完整舞蹈)

A lightweight, pure-native C++ multi-dance animation override mod for ELDEN RING NIGHTREIGN (tested on 1.03.3.0) featuring 17 built-in 3D dances, enemy group dancing, and a scrollable in-game Hold-I Dance Order & Enable Menu.

一款用于《艾尔登法环：黑夜君临》（实测 1.03.3.0）的轻量原生 C++ 多舞蹈动作 Mod（v1.4.0）：

内置 17 套完整 3D 舞蹈动作：
骑马舞（完整版 3:36） — GangnamStyle
骑马舞（经典循环版 7.2s） — GangnamStyleClassic
橙色正义 — OrangeJustice
极乐净土（完整版 3:38） — GokurakuJodo
琵琶曲（加强版 1:05） — PipaQu
迈克尔·杰克逊 Thriller（全四段 1:50） — MichaelJackson
鬼步舞 Electro Shuffle — Shuffle
科目三（2:35） — Kemu3
桃源恋歌（3:43） — Taoyuan
寄明月（3:51） — Jimingyue
海草舞（2:37） — Haicao
野狼 Disco（1:55） — YelangDisco
晚安大小姐（0:36） — WananXiaojie
热爱105℃的你（1:40） — Reai105
芒种（2:50） — Mangzhong
兰亭序（1:53） — Lantingxu
书记舞 Chika Dance（1:32） — Shujiwu
按 P 键：仅玩家角色跳当前舞蹈（再按一次恢复正常）。
按 O 键：玩家 + 周围 30 米内所有支持骨骼的人形敌人一起跳当前舞蹈（再按一次恢复正常）。
短按 I 键：仅在已勾选启用的舞蹈中，按自定义顺序循环切换。
长按 I 键（≥ 0.45 秒）：打开支持滚轮滚动的「舞蹈顺序与启用菜单」悬浮窗，可勾选 [✓] 启用/禁用任意舞蹈、上下调整轮播顺序或立即切舞（自动保存到 GangnamDanceMod.ini）。
Features / 特性
Vanilla-Safe & Save-Agnostic：不修改任何原版游戏文件，不绑定特定存档，直接兼容基米包（NightreignModLauncher）与任意 ME3 配置。
Scrollable Hold-I Menu：纯 Win32 GDI 悬浮菜单（无 D3D12 Hook、无 COM 依赖），带滚动条与鼠标滚轮支持，支持鼠标点击复选框/拖动窗口及键盘操作（↑/↓ 选行，Q/E 或 PgUp/PgDn 调顺序，Space 启/禁，Enter 立即切换，ESC 关闭），自动持久化到 DanceOrder= 与 DisabledDances=。
Universal Enemy Retargeting & High Performance：自动解析敌人 hkaSkeleton 骨骼坐标系与 T-Pose 校准，预计算精简核心骨骼链（activeBones ~30 根骨骼）+ 6 Hz 分摊扫描缓存，多人同屏跟跳丝滑不掉帧。
Zero COM / Media Foundation Conflict：纯 KERNEL32 + USER32 + GDI32 + WINMM 实现，不加载 mfplat.dll / ole32.dll。
NR-PoseRetarget Compatible：自动检测并串联在 NR-PoseRetarget.dll 之前，兼容自定义外观皮肤。
Installation / 安装方法
1. 基米包启动器（NightreignModLauncher）
在 Releases 页面下载 Dancemod.zip。
打开基米包启动器 → Mod 管理 → 点击 「导入 Mod」，直接选择该 .zip 压缩包。
在插件列表中勾选启用本 Mod，正常启动游戏即可。
2. ME3 独立使用（Mod Engine 3）

将解压后的 GangnamDanceMod.dll 添加到你的 .me3 配置的 [[natives]] 中即可：

toml
[[natives]]
path = "path/to/GangnamDanceMod.dll"
Adding Custom Music (BGM) / 添加背景音乐

为遵守开源与音乐版权规范，本公开仓库及 Release 不包含任何商业版权音频文件。

如需开启伴舞音乐，只需把 .wav 音频文件放到 GangnamDanceMod.dll 同目录或 assets\ 子目录下（例如 gangnam_style.wav、orange_justice.wav、gokuraku_jodo.wav、pipa_qu.wav、mj_thriller.wav、shuffle.wav、kemu3.wav、taoyuan.wav、jimingyue.wav、haicao.wav、yelang.wav、wanan.wav、reai105.wav、mangzhong.wav、lantingxu.wav、shujiwu.wav），或在 GangnamDanceMod.ini 中配置 Music_<Key>=路径。未放音频文件时默认静音起舞。

Build from Source / 从源码编译

需要 Visual Studio 2022（安装 C++ 桌面开发工具链）：

bat
build.bat
Disclaimer / 免责声明
仅限离线 / 私人联机 / Mod 存档环境下娱乐使用，切勿在官方反作弊联机环境使用。
本仓库代码采用 MIT 协议开源，不含任何受版权保护的游戏资产或商业音乐文件。

基米包使用方法:
导入压缩包即可使用
<img width="724" height="467" alt="image" src="https://github.com/user-attachments/assets/012d56fd-92f4-4f73-93ad-a9540f713f27" />
<img width="508" height="339" alt="image" src="https://github.com/user-attachments/assets/195c0efb-6c43-4966-927a-ad482e1f10fd" />
