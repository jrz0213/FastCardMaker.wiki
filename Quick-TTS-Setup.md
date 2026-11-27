# 本地 TTS 快速安装（Qwen3-TTS）

本教程先安装插件，再配置一个使用预设音色的本地模型。首次下载模型需要联网和磁盘空间，首次加载可能较慢。操作遇到问题时，请参考 [按系统手动安装](Manual-TTS-Setup) 和 [本地 TTS 使用说明](Local-TTS)。

## 使用 Codex 或其他工作平台安装

1. 打开 **FastCM → 选项 → TTS 配置**，点击左下角 **新增配置**，选择 **本地 TTS**（Qwen3-TTS）或 **脚本模式**（其他模型）。
2. 在右侧点击 **复制安装提示词**，打开 Codex、WorkBuddy 或其他支持本机操作的工作平台，粘贴并发送。按照对话选择模型、设备和精度，让它安装环境并实际测试。
3. 复制 AI 返回的完整 JSON 对象。回到 TTS 配置，点击 **粘贴生成的配置**，粘贴并确认。插件会新增配置；检查名称、路径和其他参数。
4. 在插件中点击 **测试语音合成**并播放，确认后点击 **确定**保存。选择脚本模式时，代码会由插件保存为脚本文件；脚本必须将音频写入传入的路径并返回该路径。
5. 在 **FastCM → 选项**为字段选择这份 TTS 配置，先查询几条笔记验证效果。

**本地 TTS 界面示例：**右侧两个按钮分别用于复制提示词和粘贴配置；测试按钮在左侧。截图为示例配置，Python 路径需要由安装过程填写。

![本地 TTS 配置界面，右侧为复制提示词与粘贴配置按钮](https://raw.githubusercontent.com/wiki/jrz0213/FastCardMaker/images/tts-local-setup.png)

**脚本模式界面示例：**脚本模式会复制专用提示词，要求返回完整脚本和配置。脚本配置使用 `connection: local-script`，本地 Qwen 配置使用 `connection: local`。生成的脚本代码也可以选择“脚本代码”手动粘贴。

![TTS 脚本模式配置界面](https://raw.githubusercontent.com/wiki/jrz0213/FastCardMaker/images/tts-script-setup.png)

**Python 可执行文件**是运行代码的程序，例如 Windows 虚拟环境中的 `python.exe`；下拉框会列出系统 PATH 中发现的 Python，也可以手动填写。**脚本地址**是负责生成音频的 `.py` 文件。两者用途不同。如果选择“脚本代码”，插件会保存脚本，无需手动指定脚本地址。Python 所在环境仍需安装模型依赖。

如果你的插件没有这两个按钮，请先更新到包含此功能的版本，或按下方手动步骤设置，或请 Codex 将生成的配置保存成 JSON，再到 **插件设置 → 通用设置 → 导入配置**导入。

## 粘贴的配置是什么样的？

以下是本地 Qwen TTS 的**示例结构**。请使用 Codex 根据你的电脑生成的实际 Python 路径和参数，不要直接照抄示例路径：

```json
{
  "name": "本地 Qwen3-TTS",
  "provider": "qwen3",
  "connection": "local",
  "python": "C:\\ai-tts\\venv\\Scripts\\python.exe",
  "model": "Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice",
  "voice": "Vivian",
  "device": "auto",
  "parameters": {
    "load": {"dtype": "float32"},
    "generate": {"language": "Auto"}
  }
}
```

脚本模式则使用 `provider: custom` 和 `connection: local-script`，同时提供 Python 可执行文件路径，以及脚本代码或脚本文件路径。返回代码时，在 JSON 的 `script` 字段中放入完整代码；插件会保存代码。脚本生成的 WAV 或 MP3 会被自动识别。

## 音色与自定义参数

安装提示词会让 Codex 或其他工作平台说明：更换预设音色和使用音色克隆分别需要什么，并优先考虑适合日常使用的通用模型。你可以根据说明再决定模型和音色。

本地 Qwen3-TTS 在 **更多配置 → TTS 自定义参数（JSON）**中支持设置参数。复制生成的配置时，JSON 中的 `parameters` 会填入这里：`load` 用于模型加载参数，`generate` 用于语音生成参数。例如（是否支持取决于模型、设备和依赖版本）：

```json
{
  "load": {"dtype": "float32"},
  "generate": {"language": "Auto"}
}
```

`dtype` 是精度设置示例；请让工作平台根据你的设备选择适用的值。音色克隆可能需要参考音频和对应的文字，参数依所选模型而定。留空表示使用引擎默认设置。参数报错时，先核对模型和依赖版本，必要时清空参数重新测试。

脚本模式由生成的脚本自行处理模型和生成参数；让工作平台在代码中配置，不需要在 Qwen 的自定义参数栏填写。

## 手动安装

## 1. 准备插件和 Python

1. 安装 FastCard Maker 并重启 Anki，进入 **FastCM → 选项 → TTS 配置**。
2. 安装 [Python 3.12](https://www.python.org/downloads/)。Windows 安装时勾选 **Add Python to PATH**；Ubuntu 可以使用系统提供的 Python 和 venv，详见手动教程。
3. 打开终端：Windows 按 **Win + R**，输入 `powershell`；macOS 按 **Command + 空格**，输入“终端”；Ubuntu 按 **Ctrl + Alt + T**。

## 2. 安装运行环境

Windows PowerShell，逐行运行：

```powershell
mkdir "$env:USERPROFILE\fastcm-tts"
py -3.12 -m venv "$env:USERPROFILE\fastcm-tts\venv"
& "$env:USERPROFILE\fastcm-tts\venv\Scripts\python.exe" -m pip install -U pip
& "$env:USERPROFILE\fastcm-tts\venv\Scripts\python.exe" -m pip install qwen-tts
& "$env:USERPROFILE\fastcm-tts\venv\Scripts\python.exe" -c "import sys; print(sys.executable)"
```

macOS，逐行运行：

```sh
mkdir -p "$HOME/fastcm-tts"
python3.12 -m venv "$HOME/fastcm-tts/venv"
"$HOME/fastcm-tts/venv/bin/python" -m pip install -U pip
"$HOME/fastcm-tts/venv/bin/python" -m pip install qwen-tts
"$HOME/fastcm-tts/venv/bin/python" -c "import sys; print(sys.executable)"
```

Ubuntu，逐行运行：

```sh
sudo apt update
sudo apt install python3 python3-venv python3-pip
mkdir -p "$HOME/fastcm-tts"
python3 -m venv "$HOME/fastcm-tts/venv"
"$HOME/fastcm-tts/venv/bin/python" -m pip install -U pip
"$HOME/fastcm-tts/venv/bin/python" -m pip install qwen-tts
"$HOME/fastcm-tts/venv/bin/python" -c "import sys; print(sys.executable)"
```

复制最后一条命令输出的 Python 路径，下一步要用。安装如果失败，请检查 Python 版本和终端错误信息；CUDA 环境还需安装适合本机的 PyTorch，按 [PyTorch 官方选择器](https://pytorch.org/get-started/locally/)的指引操作。

## 3. 在插件中配置并测试

1. 在 **TTS 配置**选择 **新增配置 → 本地 TTS**。
2. **Python 可执行文件**填入刚刚复制的路径。模型选择 `Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice`；这是较小的预设音色模型，首次使用会下载模型。音色填 `Ryan`，设备先选 **自动选择**。 这只是一个示例，也可以选择其他模型和受该模型支持的音色；各模型的功能和音色选项请参阅 [Qwen3-TTS 官方文档](https://github.com/QwenLM/Qwen3-TTS)。
3. 点击 **测试语音合成**，输入测试文字并播放，确认后保存。不同设备的加载和合成速度不同。
4. 在 **FastCM → 选项**中，为目标字段选择刚保存的 TTS 配置作为内容来源。模板留空时读取当前字段，并在文字后添加音频；例如填 `{{例句}}{{sound:例句}}` 可朗读例句字段。保存后先查询几条笔记测试。

生成的音频保存在 Anki 媒体目录，可随媒体同步。若卡片没有显示或播放，请确认卡片模板包含对应字段。

## 其他模型与自动化协助

1.7B 模型通常需要更多内存；Base 用于参考音频克隆，参数与 CustomVoice 不同。模型选择、音色克隆和故障排查请看 [本地 TTS 使用说明](Local-TTS)。你也可以把本页链接发给熟悉电脑环境的 AI，请其根据系统、显卡和需求协助安装；执行命令前先检查内容，安装结果仍需在插件里测试。
