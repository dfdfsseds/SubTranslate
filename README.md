# SubTranslate 实时翻译

![SubTranslate 工作流程](assets/workflow.svg)

**Windows 桌面实时字幕与翻译工具**：捕获系统声音 → 本地语音识别 → 本地 / 在线翻译 → 字幕浮窗显示。
边看视频、直播或开会，边把英语 / 日语实时转成中文字幕。

[![Release](https://img.shields.io/github/v/release/dfdfsseds/SubTranslate?label=release)](https://github.com/dfdfsseds/SubTranslate/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-4c8bf5)](https://github.com/dfdfsseds/SubTranslate/releases/latest)

## 功能

- **系统声音实时识别**：基于 WASAPI 回环采集，直接听电脑正在播放的声音，支持英语 / 日语自动检测。
- **本地识别 + 本地翻译**：Whisper.cpp GPU 加速 + CTranslate2 本地翻译模型（M2M-100 / NLLB-200），断网也能用。
- **英文翻译可切换**：「声音与语言 → 英文翻译」可选谷歌优先（本地先出字幕，谷歌结果回来替换）或纯本地 M2M。
- **双语字幕浮窗**：原文 + 译文显示；支持鼠标穿透、字幕置顶、全屏宽。
- **快捷工具**：`F8` / `Ctrl+Alt+T` 翻译剪贴板文字；`F10` / `Ctrl+Alt+L` 显示 / 隐藏窗口。
- **模型管理**：软件内按需下载 / 删除模型，右上角提供「推荐搭配」，不用把大模型塞进安装包。

## 下载与安装

前往 **[Releases](https://github.com/dfdfsseds/SubTranslate/releases/latest)** 下载。

### 方式 A：完整运行环境版（推荐新手）

下载 **`SubTranslate-Setup-1.0.0-FullRuntime.exe`**（约 895 MB）→ 双击安装 → 打开软件 → 在「模型与服务」下载模型 → 点「应用并重启服务」。

自带 whisper-server、CUDA 运行库和内置 Python，**不需要再下载运行环境包**，装好后直接下载模型即可。

### 方式 B：本体版（体积小，按需补环境）

| 文件 | 大小 | 作用 |
| --- | ---: | --- |
| `SubTranslate-Setup-1.0.0.exe` | 约 2.2 MB | 程序本体 |
| `SubTranslate-Runtime-1.0.0.zip` | 约 1.4 GB | 运行环境包（`bin` + `python`，不含模型） |

1. 下载并安装 `SubTranslate-Setup-1.0.0.exe`，打开软件。
2. 点击窗口左侧的小箭头展开侧栏，进入 **「模型与服务」**。
3. 点击 **「下载运行环境…」**，从夸克网盘或 Releases 下载 `SubTranslate-Runtime-1.0.0.zip`，再点 **「本地 zip 安装…」** 选择它。
4. 等待安装完成 → 关闭并重新启动软件 → 在「模型与服务」下载模型 → 点「应用并重启服务」。

> 夸克网盘备用下载：<https://pan.quark.cn/s/8ad5d51cf381>

## 首次使用

1. 打开 SubTranslate 实时翻译。
2. 进入 **「模型与服务」**，按右上角「推荐搭配」勾选并下载所需模型，然后点 **「应用并重启服务」**。
3. 进入 **「声音与语言」**，选择识别语言、目标语言；英文翻译可选「谷歌」或「本地 M2M」。
4. 回到主界面点 **「开始听」**，播放任意视频 / 直播即可看到字幕。可按需打开「字幕置顶」「全屏宽」；字幕窗支持鼠标穿透。

## 安装教程图解（本体版）

<details>
<summary>点开查看：本体版配置运行环境 4 步截图</summary>

**第 1 步：打开 SubTranslate**

<img width="520" alt="打开 SubTranslate" src="https://github.com/user-attachments/assets/a35d591f-c991-4789-b86d-3504f786d2fd" />

**第 2 步：点击左侧小箭头 → 选择「模型与服务」**

<img width="520" alt="选择模型与服务" src="https://github.com/user-attachments/assets/26478fd1-b540-41ea-b9a2-3bcfb4d5e852" />

**第 3 步：点击「下载运行环境…」**

<img width="520" alt="下载运行环境" src="https://github.com/user-attachments/assets/427cb742-be97-43b9-bad4-1e0ccf57bd75" />

**第 4 步：点击「本地 zip 安装…」，选择下载好的 `SubTranslate-Runtime-1.0.0.zip`**

<img width="520" alt="本地 zip 安装" src="https://github.com/user-attachments/assets/cda7bf77-bf82-49ff-95ec-bd9f507f2c18" />

</details>

## 常见问题

**识别服务启动失败 / 提示缺少运行环境？**
使用完整运行环境版，或按上面的教程给本体版安装 `SubTranslate-Runtime-1.0.0.zip`。

**模型太大，能不能只下载需要的？**
可以。软件内每个模型都可以单独下载 / 删除，「勾选」表示允许运行。

**英文翻译用谷歌还是本地？**
「声音与语言 → 英文翻译」里切换：谷歌更准，本地更快；断网或谷歌失败时会自动回退本地。

**快捷键是什么？**
`F8` / `Ctrl+Alt+T` 翻译剪贴板文字；`F10` / `Ctrl+Alt+L` 显示 / 隐藏窗口。更多说明见左侧箭头 →「通用」。

**夸克网盘下载慢？**
可以到 GitHub Releases 下载同样的文件。

## 说明

- 模型文件较大，不放进仓库和安装包，请按需在软件内下载。
- 仓库保存说明文档；`SubTranslate.exe`、运行环境等文件请从 Releases 下载。
- 遇到问题欢迎提 Issue，附上报错截图和 `log.txt`、`local_mt.log` 会更好定位。

---

如遇到bug，可以让ai来修，如果闲麻烦请找我邮箱3872881534@qq.com。