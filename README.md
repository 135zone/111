[README.md](https://github.com/user-attachments/files/36859067/README.md)
# pc-to-mobile · 端游改手游技能包

给 AI Agent 用的技能包：把 Windows 端游移植成手机上能玩的版本。

## 安装

```powershell
# 方式一：解压到个人技能目录
#   把 pc-to-mobile 文件夹整个放到：
#   C:\Users\<你>\.config\alma\skills\pc-to-mobile
#   然后 alma skill list 应该能看到它

# 方式二：从 zip 解压后复制
Expand-Archive .\pc-to-mobile-1.0.0.zip -DestinationPath "$HOME\.config\alma\skills"
```

## 快速开始

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.config\alma\skills\pc-to-mobile\scripts\detect-engine.ps1" -Path "D:\SteamLibrary\steamapps\common\某游戏"
```

输出会告诉你引擎、架构、反作弊、推荐路线（R1/R2/R3/R4）。

## 四条路线

| 路线 | 场景 | 代价 |
|---|---|---|
| R1 重打包 | RPG Maker、Godot、Electron/NW.js、VN 引擎 | 最低 |
| R2 改工程重建 | 有工程源码（Unity/UE/Godot/Ren'Py） | 中 |
| R3 模拟层 | 无源码二进制（Unity IL2CPP、UE Shipping） | 中 |
| R4 重写 | 只有协议/服务端 | 最高 |

## 文件清单

```
SKILL.md                     主流程（问三件事 → 侦察 → 选路 → 执行 → 验收 → 报告）
README.md                    本文件
scripts/detect-engine.ps1    只读侦察脚本
references/engine-matrix.md  引擎 → 路线 → 工具 对照表
references/emulation-route.md  Winlator / GameNative / Mobox 走法 + 串流兜底
references/touch-controls.md    触屏改造 & UI / 分辨率 / 性能适配
references/verification.md      验收 6 条 + adb 命令
```

## 环境要求

- Windows + PowerShell 5.1（脚本已按 PS 5.1 的编码坑做过处理）
- R1 路线需要额外装 `pc2android`：`alma skill install spellingdragon/game-pc2and`
- 验收需要 `adb`（Android SDK platform-tools）

## 已知局限

- 引擎特征匹配是启发式的，个别引擎（如 CatSystem2）置信度较低
- 只覆盖到深度 3 层目录
- iOS 基本无法走通用路线，脚本会提示

## 许可与免责

自己写的技能包，随你用。但**移植游戏本身涉及版权**：只处理你自己拥有或有授权的游戏，不要把游戏本体、解包素材或改好的 APK 分发出去。带反作弊的联机游戏有封号风险，本包不为此负责。
