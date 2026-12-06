# Eldreda OG DX12 移植补丁

以《绝区零》3.4.0、Windows x64 和 DX12 为验收环境。补丁包含 `port.ini`、转换脚本和验收文件校验表。使用本地持有的 `Eldreda OG High Heels & Recolor v01` 原 Mod 提供网格与贴图。

## 生成并安装

1. 下载 St. Megumi 发布的 `eldreda_og_high_heels_recolor_v01.zip`，解压后确认目录中有 `Meshes` 和 `Textures`。[原 Mod 页面](https://gamebanana.com/mods/750792) · [v01 原包下载](https://gamebanana.com/dl/1918667)
2. 在本目录运行以下命令。第二个路径填一个全新的空目录。

   ```powershell
   python prepare_assets.py "D:\Mods\Eldreda OG High Heels & Recolor v01" "D:\Mods\Eldreda DX12 输出"
   ```

3. 退出游戏并备份同名文件。将输出目录的 `port.ini`、`PortMeshes` 和 `PortTextures` 放到 `ZenlessZoneZero.exe` 同级目录。
4. 在该目录下的 Project Bunny `d3dx.ini` 的 `[Include]` 节加入 `include = port.ini`，再以 `-use-d3d12` 启动游戏。

原 Mod 采用 CC BY-NC-ND 4.0。作者在发布页列出需询问许可的用途，包括分发修改后的 Mod。此补丁通过原作者提供的下载和本地转换获得素材。[原 Mod 页面](https://gamebanana.com/mods/750792) · [许可证](https://creativecommons.org/licenses/by-nc-nd/4.0/)

转换脚本会在写入前逐项核对 `资源校验.tsv` 中的 SHA-256。已从上面的 v01 下载链接重新取包并跑过转换，生成的 39 个文件与游戏验收目录逐字节一致。

## 构建实机对照用 DLL

整合测试使用了 #18 的基线和测试，以及 #16、#17 的运行时修复。可在新的目录中克隆，并在 Visual Studio x64 开发者终端复现这套源码组合。

```powershell
git clone --branch test/dx12-hotkey-draw-branch https://github.com/lsCoding666/ProjectBunny.git
Set-Location ProjectBunny
git restore --source=origin/fix/dx12-preskin-table-cache -- src/DirectX12/ModRuntime/DX12PreSkinRuntime.cpp
git restore --source=origin/fix/dx12-static-ia-bindings -- src/DirectX12/ModRuntime/DX12ModRuntimeInternal.h
cmake -S . -B build/eldreda -G Ninja -DCMAKE_BUILD_TYPE=Release -DDX12_RELEASE_TIMING=ON
cmake --build build/eldreda --target DirectX12
```

将 `build/eldreda/src/DirectX12/d3d12.dll` 与上述生成的配置和资源配套使用。该源码组合已启动游戏并成功加载配置。其他机器的构建产物可因工具链而有不同的 SHA-256。[启动对照记录](https://github.com/StarBobis/ProjectBunny/pull/18)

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
