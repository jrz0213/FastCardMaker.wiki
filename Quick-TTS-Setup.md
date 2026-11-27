# 本地 TTS 快速安装（Qwen3-TTS）

本教程先安装插件，再配置一个使用预设音色的本地模型。首次下载模型需要联网和磁盘空间，首次加载可能较慢。操作遇到问题时，请参考 [按系统手动安装](Manual-TTS-Setup) 和 [本地 TTS 使用说明](Local-TTS)。

## 推荐：复制提示词，让 Codex 协助安装

### 1. 将下面的内容复制给 Codex

在 Codex 打开一个本机工作目录，新建对话，将下面整段提示词复制到输入框并发送。Codex 可能先询问你选择的模型、音色和是否使用加速；按自己的需求回答。Codex 的界面会随版本变化。

```text
请帮我为 Anki 插件 FastCard Maker 安装并配置本地 TTS。先检查我的操作系统、Python、可用内存和显卡，并用通俗语言比较 Qwen3-TTS 0.6B 和 1.7B、CustomVoice 和 Base、CPU 和可用的 GPU 加速，以及常见精度的差异；询问我选哪一种，不要擅自选择或覆盖现有环境。

我选择后，请在独立目录安装适用于本机的 Python 环境、依赖和模型，检查 Python 路径，并用选定设备实际生成短音频测试。若有错误，请给出原因与修复步骤。不要修改 Anki 笔记、现有插件配置或删除我的文件。

完成后请输出 FastCard Maker 可导入的单个 JSON 对象，字段包括 name、provider、connection、model、voice、device、python、parameters；provider 使用 qwen3，connection 使用 local，python 和本地模型目录填写本机真实绝对路径（使用在线模型 ID 时保留模型 ID），device 使用 auto、cpu 或 cuda。parameters 使用本机模型实际需要的 load 和 generate 参数；Base 音色克隆时列出需要我提供的参考音频和参考文字。确保 JSON 字符串中的路径转义正确，不包含密钥。请清楚说明生成 20 秒音频耗时是实测还是估计，并指出它受设备影响。
```

### 2. 将配置保存为 JSON 文件

Codex 测试完成后，复制它返回的 **JSON 对象**，不要复制代码块外的说明。用记事本或其他纯文本编辑器粘贴，保存为 `fastcm-tts.json`，编码选择 UTF-8。也可以请 Codex 直接在你指定的位置生成这个 JSON 文件。检查 JSON 中的 Python、模型和参考音频路径确实存在；不要把 API Key 放进去。

### 3. 导入并测试

1. 在 Anki 中打开 **FastCM → 选项 → 插件设置 → 通用设置**。
2. 在 **配置保存**区域点击 **导入配置**，选择刚才保存的 `fastcm-tts.json`。查看路径检查和导入提示后确认；导入前先保存设置页中未保存的修改。
3. 回到 **FastCM → 选项 → TTS 配置**，选择导入的配置，检查模型、Python、设备和音色；点击 **测试语音合成**，输入文字并播放，确认后保存。
4. 在选项中将某个字段的内容来源设为该 TTS 配置，保存后先查询几条笔记，检查音频效果。

如果导入后找不到配置，先检查 JSON 是否为单个对象，且包含 `provider` 和 `connection`；也可以按照下面的手动步骤直接填写配置。**当前版本通过文件导入，不支持在 TTS 页面直接粘贴 JSON。**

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
2. **Python 可执行文件**填入刚刚复制的路径。模型选择 `Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice`；这是较小的预设音色模型，首次使用会下载模型。音色填 `Ryan`，设备先选 **自动选择**。
3. 点击 **测试语音合成**，输入测试文字并播放，确认后保存。不同设备的加载和合成速度不同。
4. 在 **FastCM → 选项**中，为目标字段选择刚保存的 TTS 配置作为内容来源。模板留空时读取当前字段，并在文字后添加音频；例如填 `{{例句}}{{sound:例句}}` 可朗读例句字段。保存后先查询几条笔记测试。

生成的音频保存在 Anki 媒体目录，可随媒体同步。若卡片没有显示或播放，请确认卡片模板包含对应字段。

## 其他模型与自动化协助

1.7B 模型通常需要更多内存；Base 用于参考音频克隆，参数与 CustomVoice 不同。模型选择、音色克隆和故障排查请看 [本地 TTS 使用说明](Local-TTS)。你也可以把本页链接发给熟悉电脑环境的 AI，请其根据系统、显卡和需求协助安装；执行命令前先检查内容，安装结果仍需在插件里测试。
