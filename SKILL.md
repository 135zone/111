---
name: pc-to-mobile
description: 把 Windows 端游改成手机上能玩的版本——先做只读侦察（引擎/架构/反作弊），再按 R1 重打包、R2 改工程重建、R3 模拟层、R4 重写 四条路线走，附触屏改造与验收清单。Use when 用户说 端游改手游、PC 游戏移植安卓、把电脑游戏弄到手机上、游戏打包 APK、Unity/Godot/RPG Maker/Ren'Py 移植到手机、IL2CPP 游戏上安卓、Winlator/GameNative/Box64 跑端游、手机玩 PC 游戏, or asks how to port a PC game to Android/iOS.
---

# 端游改手游（pc-to-mobile）

把 PC 游戏变成手机上能玩的东西。**先侦察，再选路，最后验收** —— 不要一上来就打包。

> ⚠ 版权底线：只处理你自己拥有/有权处理的游戏。不要把游戏本体、解出来的素材、改好的 APK 上传或分发。
> 联机游戏先停手：反作弊会拦，而且封号。

---

## 0. 先问清三件事（一句话就行，别追问成问卷）

| 问题 | 为什么 |
|---|---|
| 目标平台：安卓 / iOS？ | iOS 除模拟器/云游戏外基本无解，安卓是主战场 |
| 单机还是联机？ | 联机 + 反作弊 → 基本只能放弃，或只做伴侣 App |
| 有没有官方手游版 / 云游戏？ | 有就先别折腾了，直接告诉他 |

---

## 1. 侦察（必做，只读）

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.config\alma\skills\pc-to-mobile\scripts\detect-engine.ps1" -Path "<游戏根目录>"
```

> 第一行别省：PS 5.1 在中文 Windows 上默认按 936 解码，不设的话中文报告会是乱码。
> 加 `-Json` 拿结构化结果，`-OutFile report.json` 存盘（文件本身就是 UTF-8）。

脚本会告诉你：**引擎、是否 IL2CPP、架构（x86/x64/arm64）、Unity 版本、反作弊组件、有没有工程源码、推荐路线**。

**不给路径就别猜** —— 先问"游戏装在哪"。Steam 常见的：
`C:\Program Files (x86)\Steam\steamapps\common\<游戏名>`，或另一个盘符下的 `SteamLibrary\steamapps\common\`。

---

## 2. 选路线

侦察脚本会直接给出推荐（`路线` 字段），四条：

| 路线 | 什么时候用 | 代价 |
|---|---|---|
| **R1 重打包** | RPG Maker MV/MZ/VX Ace/XP/VX、Godot、Electron/NW.js、KiriKiri/Siglus/RealLive/QLIE 等 VN 引擎 | 最低，几十分钟 |
| **R2 改工程重建** | 有源码：Unity 工程、Unreal `.uproject`、Godot `project.godot`、Ren'Py | 中，看你改多少 |
| **R3 模拟层** | 无源码的二进制：Unity IL2CPP、Unreal Shipping、GameMaker | 中，靠 Winlator/GameNative 跑，性能打对折 |
| **R4 重写** | 只有协议/服务端能碰（比如 RF4） | 最高，等于做个新游戏 |

判定图：

```
有工程源码? ──是──▶ R2 改工程重建
      │
      否
      │
是 R1 支持的引擎? ──是──▶ R1 重打包（装 pc2android，一条命令）
      │
      否
      │
有反作弊(EAC/BE/...)? ──是──▶ 只做离线模拟层 or 直接劝退
      │
      否
      │
x64 单机 ──▶ R3 模拟层（Winlator / GameNative）
```

细节：`references/engine-matrix.md`

---

## 3. 执行

### R1：重打包 —— 直接借现成技能

```bash
alma skill install spellingdragon/game-pc2and      # 还没装的话
python3 <pc2android>/scripts/pc2android.py "<游戏目录>"
```

它支持：RPG Maker MV/MZ、VX Ace、XP/VX、NW.js、Electron、Godot 3/4、二十多种 VN 引擎（CrySirror 后端）。
平台：Linux/macOS 直接跑；Windows 要在 **WSL2** 里跑（要求应已开 VT-x/AMD SVM）。

⚠ 第一次跑会自己下 JDK/SDK/Gradle/Rust/NDK，要联网、要时间。

做不了的时候再走 R2/R3。

### R2：改工程重建

按引擎看 `references/touch-controls.md` 里的输入改造部分；核心就三件事：**切 Android 平台 → 输入改触屏 → UI 适配屏幕比例**。

```powershell
# Unity：ProjectSettings\ProjectVersion.txt 里有版本号
#   装 Android Build Support（含 SDK/NDK/JDK）→ Switch Platform → Player Settings:
#   Scripting Backend = IL2CPP，Target Architectures = ARM64，
#   Graphics APIs = Vulkan/GLES3，Minimum API Level = 24
```

### R3：模拟层

看 `references/emulation-route.md`：装 Winlator / GameNative → 建容器（Box64 + DXVK）→ 把游戏目录挂到容器 D: 盘 → 配虚拟按键。

### R4：重写

只在"这游戏没法跑但你有协议"的情况下走 —— 那就是另一个项目了，先跟用户确认要不要真的做。

---

## 4. 验收

**必须真机跑，不要拿"应该能行"结案。** 上传后逐条过 `references/verification.md`：

```
□ 装得上（adb install 返回 Success）
□ 开得了（冷启动到主菜单 < 30s）
□ 能玩（第一局/第一段剧情能走完，输入有响应）
□ 能存（存档，杀进程，重开，还在）
□ 不崩（logcat 无 FATAL EXCEPTION）
□ 性能（能接受，没有持续卡顿）
```

任何一条挂了都要报出来，不要只报成功的。

---

## 5. 交付报告模板

```
【端游改手游 · 报告】
游戏：<名字>  路径：<path>
引擎：Unity (IL2CPP) · x64 · Unity 2022.3.62f3  反作弊：无
路线：R3 模拟层
产出：<APK 路径 / 容器配置文件 / 工程目录>
验收：安装 ✓ 启动 ✓ 触屏 ✓ 存档 ✓ 崩溃 0  性能 <数字>
未解决：<...>
```

---

## 目录

```
pc-to-mobile/
├─ SKILL.md
├─ scripts/
│   └─ detect-engine.ps1        # 只读侦察脚本
└─ references/
    ├─ engine-matrix.md         # 引擎 → 路线 → 工具 对照表
    ├─ emulation-route.md       # Winlator / GameNative / Mobox 详细走法
    ├─ touch-controls.md        # 触屏改造 & UI/分辨率适配
    └─ verification.md          # 验收清单 + adb 命令
```

## 踩过的坑

- **PowerShell 5.1 读无 BOM 的 UTF-8 中文脚本会按 GBK 解码** → 脚本必须存成 **UTF-8 with BOM**。
- **PS 5.1 输出中文**：`Write-Output` 走宿主编码（936），管道里会乱码 → 脚本里用 `[Console]::Out.WriteLine` + 先设 `[Console]::OutputEncoding = UTF8`，调用方也要先设同一条。
- **`-join` 的优先级**比方法参数低：`Add-Foo ($a | ...) -join ' | ' 'b'` 会解析成多余参数 → 先 `$x = (...) -join ' | '` 再传 `$x`。
- 侦察脚本深度 3 层、只读；别在用户没给路径时全盘扫。
- 别把"有 APK"当成功 —— 要看第 4 节那 6 条。
- 反作弊在线游戏不要劝用户硬上，直接说清风险。
