# SubTranslate 实时翻译

SubTranslate 实时翻译 —— Windows 本地实时字幕与翻译工具：本地语音识别 + 本地/在线翻译，字幕浮窗显示。

## 下载安装

请到 [Releases](../../releases/latest) 下载：

- **SubTranslate-Setup-1.0.0-FullRuntime.exe**（推荐，约 895 MB）：自带 whisper-server / CUDA 运行库 / 内置 Python，装好后在软件内下载模型即可使用。
- **SubTranslate-Setup-1.0.0.exe**（本体版，约 2.2 MB）：只有程序本体；首次使用需要在「模型与服务 → 下载运行环境…」里安装运行环境包（`SubTranslate-Runtime-1.0.0.zip`），再下载模型。补充还需要下载另一个1.4GB的给这个SubTranslate-Setup-1.0.0.exe使用我放到最底下了教程，怎么配置环境，SubTranslate-Setup-1.0.0-FullRuntime.exe怎么配置环境并不用它已经装了

## 首次使用

1. 打开 SubTranslate 实时翻译。
2. 进入「模型与服务」下载所需模型（右上角「推荐搭配」有搭配建议）。
3. 下载完成后点「应用并重启服务」。
4. 在「声音与语言」选择识别语言、翻译语言和 English MT（谷歌 / 本地 M2M）。

## 说明

- 模型文件较大，不放进仓库和安装包，请按需在软件内下载。
- 本体版支持在线下载运行环境直链，也支持夸克网盘分享页（打开下载页 → 下载 zip → 本地 zip 安装）。
- 仓库只保存源码/说明；`SubTranslate.exe`、`NAudio.dll` 等可执行文件请从 Releases 下载。

---

如遇到bug，可以让ai来修，如果闲麻烦请找我邮箱3872881534@qq.com。
教程如何安装环境：先打开<img width="662" height="552" alt="屏幕截图 2026-12-19 191026" src="https://github.com/user-attachments/assets/1891cd34-20d7-4c98-9267-1d0ef9bc915e" />
第二步：点击左边箭头选择模型与服务<img width="657" height="583" alt="屏幕截图 2026-12-19 190847" src="https://github.com/user-attachments/assets/26478fd1-b540-41ea-b9a2-3bcfb4d5e852" />
第三步：点击下载环境<img width="652" height="586" alt="屏幕截图 2026-12-19 190904" src="https://github.com/user-attachments/assets/427cb742-be97-43b9-bad4-1e0ccf57bd75" />
第四步：点击本地zip安装<img width="662" height="552" alt="屏幕截图 2026-12-19 191026" src="https://github.com/user-attachments/assets/cda7bf77-bf82-49ff-95ec-bd9f507f2c18" />
第五步寻找1.4gb