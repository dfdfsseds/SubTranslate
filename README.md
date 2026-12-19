# SubTranslate

Windows 本地实时字幕与翻译工具：本地语音识别 + 本地/在线翻译，字幕浮窗显示。

## 下载安装

请到 [Releases](../../releases/latest) 下载：

- **SubTranslate-Setup-1.0.0-FullRuntime.exe**（推荐，约 895 MB）：自带 whisper-server / CUDA 运行库 / 内置 Python，装好后在软件内下载模型即可使用。
- **SubTranslate-Setup-1.0.0.exe**（本体版，约 2.2 MB）：只有程序本体；首次使用需要在「模型与服务 → 下载运行环境…」里安装运行环境包（`SubTranslate-Runtime-1.0.0.zip`），再下载模型。

## 首次使用

1. 打开 SubTranslate。
2. 进入「模型与服务」下载所需模型（右上角「推荐搭配」有搭配建议）。
3. 下载完成后点「应用并重启服务」。
4. 在「声音与语言」选择识别语言、翻译语言和 English MT（谷歌 / 本地 M2M）。

## 说明

- 模型文件较大，不放进仓库和安装包，请按需在软件内下载。
- 本体版支持在线下载运行环境直链，也支持夸克网盘分享页（打开下载页 → 下载 zip → 本地 zip 安装）。
- 仓库只保存源码/说明；`SubTranslate.exe`、`NAudio.dll` 等可执行文件请从 Releases 下载。

---

如遇到bug，可以让ai来修，如果闲麻烦请找我邮箱3872881534@qq.com