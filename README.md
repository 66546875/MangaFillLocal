# MangaFill Local

**Photoshop 本地漫画修补插件**：在 Photoshop 里圈住框外拟声词、手写字，点一下，让本机 AI 把选区重建成背景、皮肤或线条，并作为新的透明图层放回原文档。原图层不会被改动。

- **完全本地运行**：图片只在 `127.0.0.1:8765` 回环传输，不上传云端，不需要 API Key，也没有遥测。
- **双引擎**：**RORem 智能修补**（默认，生成式，NVIDIA GPU）＋ **LaMa 快速修补**（CPU 兜底，不生成新物体）。
- **支持中文提示词**：随包 `opus-mt-zh-en` 模型在本地翻译成英文，再送入 RORem。
- **开箱即用**：便携包已带 Python 3.10.4、运行依赖、模型和 CUDA 运行时；不用装 Python、不用 `pip install`，也不用联网下载模型。

> RORem 是扩散生成模型，大蒙版仍可能编造内容。请使用小选区；效果不理想时切 LaMa 或回到原图层重试。

## 下载与安装

前往 **[Releases](https://github.com/66546875/MangaFillLocal/releases/latest)** 下载 `v1.2` 便携完整版。

> GitHub 单个 Release 附件必须小于 2 GiB，因此完整包分成 3 个分卷：
> `MangaFillLocal-v1.2-Portable.7z.001`、`.002`、`.003`。**三个文件都要下载，并放在同一个文件夹。**

1. 用 7-Zip、WinRAR 或 Bandizip 打开 **`.001`** 分卷并解压（7-Zip 会自动读取同目录的 `.002`、`.003`，不要修改分卷文件名）。解压后约 **6.2 GiB**；分卷合计约 **4.83 GiB**。
2. **整个解压路径必须是纯英文**（可以有空格和数字，但不能有中文，上级文件夹也不行），例如 `D:\Tools\MangaFillLocal-v1.2-Portable`。如果 Windows 用户名是中文，可以放到 `C:\Users\Public\Documents\MangaFillLocal-v1.2-Portable`。
3. 双击解压目录里的 **`install.bat`**，看到绿色“已安装”后，**完全退出并重新打开 Photoshop**。
4. 打开 **窗口 → 扩展功能（旧版） → MangaFill Local**（不同版本可能在“增效工具 / 扩展”下）。在原图层用选框/套索圈住要移除的字，点击修补按钮。完成后会生成新的 `AI 修补 <时间戳>` 透明图层。

### 运行要求

| 项目 | 要求 |
|---|---|
| 系统 | Windows 10 / 11，64 位 |
| Photoshop | 2023 或更新（CEP 版本）；已在 Photoshop 2026 27.0 实测 |
| 显卡 | RORem 需要 NVIDIA GPU 和正常驱动（GTX 1070 8 GB 实测可用，建议 8 GB 显存起）。没有 NVIDIA 显卡时面板自动只保留 LaMa（CPU） |
| 磁盘 | 分卷合计约 4.83 GiB；完整解压约 6.2 GiB |
| 网络 / 环境 | 不用联网，不用安装 Python / pip，无需 API Key；模型、依赖全部随包 |

**路径含中文会失败**：RORem 的 `sd.cpp` 与翻译用的 `sentencepiece` 原生库无法读取非 ASCII 路径。`install.bat` 会在安装前检查并给出可用的英文路径示例。

## 使用说明

- Release 附件中的 **`MangaFillLocal-v1.2 中文使用说明.docx`** 是带封面、面板图解、参数表和排障的完整 Word 手册（12 页，推荐转发给使用者）。
- 也可直接查看本仓库的 [中文使用说明.docx](./MangaFillLocal-v1.2-中文使用说明.docx)。
- 解压目录里同时带有 `先读我.txt`（三步速览）与 `README.md`（Markdown 完整说明）。

### 三步上手

1. 完整解压 `.7z.001` 到纯英文、可写、空间足够的本机目录。
2. 双击 `install.bat`，然后完全重启 Photoshop。
3. 选中漫画页上要移除的框外字（建议四周多留 2–6 px，把描边一起框入），用 RORem 修补；效果不好就回原图层缩小选区、换种子，或切 LaMa。

### 常见问题

- **面板不显示**：确认 `install.bat` 成功，完全重启了 Photoshop；菜单名随版本可能是“扩展功能（旧版）”或“增效工具 / 扩展”。
- **面板离线 / 启动失败**：先双击解压目录的 `start_backend.bat` 看报错；再看 `backend\launcher.log`、`backend\server.log`。确认包已完整解压，且 `runtime\python\python.exe`、`runtime\pydeps`、`runtime\sdcpp\sd-cli.exe`、`models` 都在（大 DLL / EXE 可能被杀毒软件隔离）。
- **没有 RORem**：命令行运行 `nvidia-smi` 检查驱动；没有 NVIDIA 显卡时只用 LaMa 是正常降级。RORem 为 CUDA 12 x64 构建。
- **移动或改名解压目录后**：在新位置重新双击 `install.bat`。
- **卸载**：关闭 Photoshop，删除 `%APPDATA%\Adobe\CEP\extensions\local.mangafill.aiinpaint` 和整个解压目录。

更完整的中文排障、自检命令、模型来源与许可信息见 Word 手册。

## 隐私与许可

所有图像处理都在本机完成：Photoshop → `127.0.0.1:8765` → 本机模型，不上传任何外部服务器。

本项目使用或包含的第三方组件包括 RORem-mixed GGUF、SDXL Inpainting 组件、stable-diffusion.cpp、LaMa Manga ONNX、Helsinki-NLP/opus-mt-zh-en、Python、PyTorch、ONNX Runtime、OpenCV、Transformers 等，各自遵循其上游许可；详见 Word 手册第 07 节和 `README.md`。本插件是本地个人使用的未签名 CEP 扩展，不是 Adobe Exchange 商店版本。

## 校验

发布附件中的校验值见 `SHA256SUMS.txt`（或 `*.sha256.txt`）。下载完成后可在 PowerShell 中校验：

```powershell
Get-FileHash .\MangaFillLocal-v1.2-Portable.7z.001 -Algorithm SHA256
```

三个分卷需全部校验后再解压。
