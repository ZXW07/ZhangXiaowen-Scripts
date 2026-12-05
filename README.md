# ZhangXiaowen Scripts

ZhangXiaowen 的 REAPER 脚本与 JSFX 合集，通过 ReaPack 安装和自动更新。

## 安装

1. 先安装 [ReaPack](https://reapack.com/)（REAPER 扩展）。
2. 打开 `Extensions → ReaPack → Import repositories…`。
3. 粘贴下面的地址并确认：

   `https://github.com/ZXW07/ZhangXiaowen-Scripts/raw/main/index.xml`

4. 打开 `Browse packages`，选择需要的包，右键 `Install`。

## 更新

在 ReaPack 中执行 `Synchronize packages`。也可以在 ReaPack 设置中开启启动时自动同步。

## 包含的包

| 类型 | 分类 | 说明 |
| --- | --- | --- |
| JSFX | Reverb | VahahaVintageVerb Simple：VintageVerb 风格算法混响，5 种空间模式、3 种色彩、4 组预设 |

安装后的位置（ReaPack 会以仓库名 `ZhangXiaowen Scripts` 作为顶层文件夹）：

- JSFX：`REAPER 资源目录/Effects/ZhangXiaowen Scripts/<分类>/`（例如 `Reverb/`）
- Lua 脚本：`REAPER 资源目录/Scripts/ZhangXiaowen Scripts/<分类>/`（例如 `Reverb/`）
