# Eldreda OG DX12 移植补丁

以《绝区零》3.4.0、Windows x64 和 DX12 为验收环境。补丁包含 `port.ini`、转换脚本和验收文件校验表。使用本地持有的 `Eldreda OG High Heels & Recolor v01` 原 Mod 提供网格与贴图。

## 生成并安装

1. 准备原 Mod 的解压目录，确认其中有 `Meshes` 和 `Textures`。
2. 在本目录运行以下命令。第二个路径填一个全新的空目录。

   ```powershell
   python prepare_assets.py "D:\Mods\Eldreda OG High Heels & Recolor v01" "D:\Mods\Eldreda DX12 输出"
   ```

3. 退出游戏并备份同名文件。将输出目录的 `port.ini`、`PortMeshes` 和 `PortTextures` 放到 `ZenlessZoneZero.exe` 同级目录。
4. 在该目录下的 Project Bunny `d3dx.ini` 的 `[Include]` 节加入 `include = port.ini`，再以 `-use-d3d12` 启动游戏。

实机验收使用基于 Project Bunny `v1.3.31` 的本地修复构建。验收 DLL 的 SHA-256 为 `8027721F1A0B60F8AE473D643DD3100BF54C05D3615FDEE66DA1FD817D11BED8`。此处记录的是该构建的验证结果。

转换脚本会逐项核对 `资源校验.tsv` 中的 SHA-256，确认生成的配置、网格和贴图与验收时一致，再写入输出目录。

## 按键与验收

| 按键 | 用途 |
| --- | --- |
| `→` | 显示或隐藏披风 |
| `Ctrl + →` | 切换连体衣 |
| `0` | 切换鞋跟 |
| `↑` | 切换头发颜色 |
| `Ctrl + 9` | 切换披风颜色 |
| `↓` / `Ctrl + ↓` | 切换衣装颜色／肤色 |
| `Ctrl + 0` | 切换手套颜色 |
| `←` / `Ctrl + ←` | 切换衣装／手套光泽 |

数字键使用主键盘上方的数字行。既有 `Ctrl + ↑` 绑定是原 Mod 的头发光泽预留项，原配置没有对应的画面效果。

角色界面和大世界均已验证可见换装与换色。按键链路验证同时检查了热键触发、变量更新以及绘制结果。披风正面内侧和外侧均随 `Ctrl + 9` 换色。
