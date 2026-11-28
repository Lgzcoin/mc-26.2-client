# MC 26.2 PCL 便携整合包

一个尽量简单的 Minecraft 26.2 客户端包：**PCL 2.14 + 已装好的信息/自动化模组**。解压后双击启动器，第一次在 PCL 里下载一次 26.2 + Fabric 就能玩。

## 下载

到 [Releases](https://github.com/Lgzcoin/mc-26.2-client/releases) 下载：

- `MC26.2-PCL-client-1.0.3.zip`
- `MC26.2-PCL-client-1.0.3.zip.sha256`（校验用）

## 包里有什么

```text
MC26.2-PCL整合包/
  Plain Craft Launcher 2.exe   PCL 2.14.0.0 官方原版
  启动PCL.bat                  双击启动，不需要管理员权限
  使用说明.txt
  Minecraft工具使用教程.md
  PCL-LICENCE.txt
  .minecraft/
    mods/
      autominer-1.15.3.jar
      infotools-1.6.2.jar
      fabric-api-0.161.0+26.2.jar
      baritone-api-fabric-1.19.0.jar
```

不含 Minecraft 26.2 游戏本体。第一次打开 PCL 后下载一次，之后启动不再重复下载。

不含 `seedfinder`（按作者要求，种子模组不公开上传）。

## 第一次使用

1. 解压到 `D:\MC26.2` 这类普通目录，别放中文路径、OneDrive 或 `Program Files`。
2. 双击 `启动PCL.bat`。
3. PCL 顶部“下载” → Minecraft `26.2` → Fabric `0.19.3` → 安装。
4. Java 选 `25`；没有就按 PCL 提示下载 Java 25。
5. 回“启动”，选 `26.2-Fabric`，启动。

**不要点 PCL 更新到 2.99。** 2.99 起官方移除了 Minecraft 游戏下载；这个包用 2.14 才能从零下载 26.2。误更新就删掉启动器重新解压。

## 模组没加载怎么办

PCL 默认没开版本隔离，`.minecraft\mods` 会直接生效。

如果进游戏按 `M` / `V` 没反应，说明开了版本隔离：

1. PCL 首页 → 版本设置 → Mod 管理。
2. 点“打开 Mod 文件夹”。
3. 把 `.minecraft\mods` 里 4 个 jar 复制进去。
4. 重启游戏。

## 最常用按键

- `M`：自动采矿助手
- `C`：准星对着箱子/木桶/潜影盒，记录存矿箱
- `V`：鼠标指着一格 / 准星对着展示框或掉落物，显示物品名、ID、数量、耐久、行情、附近最低卖店、参考价
- `F7`：开始/结束录制宏（箱子/菜单界面打开时也能结束并保存）
- `F8`：回放宏
- `Shift+F`：打开服务器菜单（可以用宏录这个组合键）

## Shift+F 菜单宏

1. 站在游戏里，不要打开界面。
2. 按 `F7` 开始全局录制。
3. 按 `Shift+F` 打开服务器菜单，点菜单按钮。
4. 按 `F7` 结束。
5. 以后按 `F8`，会先发 `Shift+F`，等菜单打开再点。

宏文件在 `游戏目录\宏\全局.txt`，可直接用记事本改。

## 版本与来源

- Minecraft 26.2 / Fabric Loader 0.19.3 / Java 25
- [PCL 2.14](https://github.com/Meloong-Git/PCL)
- [autominer 1.15.3](https://github.com/Lgzcoin/mc-auto-miner)
- [infotools 1.6.2](https://github.com/Lgzcoin/mc-info-tools)
- [Fabric API 0.161.0+26.2](https://modrinth.com/mod/fabric-api)
- [Baritone API 1.19.0](https://github.com/cabaletta/baritone)

PCL 使用其自带的分发许可，许可文件已放在包内。其他模组版权归各自作者所有。
