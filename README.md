# New LovePlus++ Cheat Collection

A community-maintained cheat collection for **New LovePlus+**.

## ⚠️ Compatibility Notice / 兼容性声明

**This cheat collection is specifically designed for:**

- Chinese fan translation version **2.2.2**
- Based on the unofficial "洗衣机翻" Chinese translation.

**本项目适用于B站YURI民间汉化版 2.2.2（基于洗衣机翻汉化版）。**

Memory addresses may differ between game versions, regions, and translations. Compatibility with the original Japanese release or other versions is NOT guaranteed.

其他版本、日文原版及不同汉化版本的内存地址可能存在偏移，请勿直接套用。

## Files / 文件

- `00040000000F4E00.txt` — Chinese labels / 中文名称
- `00040000000F4E00_EN.txt` — English labels / 英文名称

Both files contain the same cheat instructions. Only the bracketed descriptions are translated; the code lines are intended to remain identical.
两个文件的金手指指令相同，仅翻译方括号内的功能名称；机器指令不应有差异。

## Features / 功能列表

| Cheat | Description | Status |
|---|---|---|
| Ignore Line of Sight | 无视视线 | Tested |
| Date Location Level Up | 约会地点踩点后快速满级 | Tested |
| Date Location Lv.3 | 已开放地点直接按 Lv.3 计算 | Experimental |
| Pink Hearts | 粉色爱心快速收集 | Tested |
| Yellow Hearts | 黄色爱心快速集满 | Experimental |
| Freeze Star Decay | 星星衰减计时冻结 | Experimental |
| Boyfriend Power MAX V2 | 读档自动补满四项男友力 | Tested |
| Real-Time Mode Save/Exit Fix | 实时模式保存退出卡住修复 | tested; see note |
| Quiz Answer | 知识问答选错也答对 | Tested |
| Rock-Paper-Scissors | 猜拳总是获胜（三角色） | Tested |
| Skip Startup Pop-ups | 跳过启动弹窗 | Tested |
| Gallery Unlock | 回忆、梦境、迷你剧及特别画廊解锁 | Tested |
| Travel Memories Unlock | 三女主旅行回忆模拟解锁 | Experimental |
| LP Money 9999 | 读档自动补满 9999 LP | Tested |
## Important: Real-Time Save/Exit Fix / 实时模式修复特别说明

**This fix is for older Citra MMJ builds and early Azahar versions that may hang when saving and exiting Real-Time Mode. Current Azahar versions do not generally have this issue. Leave this cheat DISABLED on current versions. Only enable it if you are using an affected legacy emulator build and have confirmed the problem.**

此修复主要针对较早期的 Citra MMJ 及 Azahar 早期版本在实时模式保存退出时卡住的问题。**新版 Azahar 通常已不存在此问题，不要开启这项金手指。** 只有在使用受影响的旧模拟器版本、并确认确实出现该问题时才考虑启用。

## Installation / 安装说明

1. Use a compatible Citra/Azahar emulator.
2. Import the cheat TXT file corresponding to the game's title ID.
3. Open the game's cheat management menu.
4. Enable only the cheats you want to use.
5. Restart or reload the game when required.

使用兼容的 Citra/Azahar 模拟器，导入对应游戏 Title ID 的 TXT 金手指文件，在游戏金手指管理菜单中单独启用所需功能。

## Special Features / 特殊功能

### LP Money 9999

Automatically restores LP money to 9999 when loading a save.

金币可以正常消费，重新读取存档后自动恢复至 9999。

### Boyfriend Power MAX V2

Automatically restores all four boyfriend power attributes when loading a save.

四项男友力可以正常下降，重新读取存档后自动补满。

### Compatibility Improvements

The Boyfriend Power V2 routine has been relocated to avoid overlapping with the experimental Travel Memories Unlock routine.

男友力 V2 已迁移至独立内存区域，避免与旅行回忆实验功能发生地址冲突。

## Safety Notes / 注意事项

- Always back up your save files before using cheats.
- Do not enable multiple experimental cheats simultaneously unless tested.
- Disable experimental cheats if unexpected behavior occurs.
- Compatibility with other game versions is not guaranteed.
- No game ROMs, copyrighted game assets, or translation patches are distributed in this repository.

使用前请备份存档。实验功能请谨慎启用。本项目只分享金手指代码和研究说明，不包含游戏本体及汉化资源。

## Credits

Community research, testing and documentation.

Developed and tested through collaborative experimentation.

Contributions and bug reports are welcome.
