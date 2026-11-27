# 手动安装本地 Qwen3-TTS

## Windows

1. 从 [Python 官网](https://www.python.org/downloads/) 安装 Python 3.12，安装时勾选添加到 PATH。
2. 按 Win + R，输入 `powershell` 并回车。逐行输入：

```powershell
mkdir "$env:USERPROFILE\fastcm-tts"
py -3.12 -m venv "$env:USERPROFILE\fastcm-tts\venv"
& "$env:USERPROFILE\fastcm-tts\venv\Scripts\python.exe" -m pip install -U pip
& "$env:USERPROFILE\fastcm-tts\venv\Scripts\python.exe" -m pip install qwen-tts
```

3. 在「TTS 配置 → 本地 TTS」的 Python 可执行文件中填写 `C:\Users\你的用户名\fastcm-tts\venv\Scripts\python.exe`，选择模型和设备。

## macOS

1. 从 [Python 官网](https://www.python.org/downloads/macos/) 安装 Python 3.12。
2. 按 Command + 空格，输入「终端」并回车。逐行输入：

```sh
mkdir -p "$HOME/fastcm-tts"
python3.12 -m venv "$HOME/fastcm-tts/venv"
"$HOME/fastcm-tts/venv/bin/python" -m pip install -U pip
"$HOME/fastcm-tts/venv/bin/python" -m pip install qwen-tts
"$HOME/fastcm-tts/venv/bin/python" -c "import sys; print(sys.executable)"
```

3. 复制最后显示的路径到插件的 Python 可执行文件栏。

## Ubuntu

1. 按 Ctrl + Alt + T 打开终端。下面的命令适用于 Ubuntu，安装系统提供的 Python 和虚拟环境组件。
2. 逐行输入：

```sh
sudo apt update
sudo apt install python3 python3-venv python3-pip
mkdir -p "$HOME/fastcm-tts"
python3 -m venv "$HOME/fastcm-tts/venv"
"$HOME/fastcm-tts/venv/bin/python" -m pip install -U pip
"$HOME/fastcm-tts/venv/bin/python" -m pip install qwen-tts
"$HOME/fastcm-tts/venv/bin/python" -c "import sys; print(sys.executable)"
```

3. 复制最后显示的路径到插件的 Python 可执行文件栏。

## 选择模型

可在插件模型栏填入 `Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice`。首次运行时需要联网下载模型；已有模型则填写本地目录。预设音色可填写 `Vivian`。Base 模型需要参考录音路径及对应的参考文字。

如使用 NVIDIA 显卡，请在 [PyTorch 安装页面](https://pytorch.org/get-started/locally/) 选择系统、Pip 和适合显卡的 CUDA 版本，在该环境中安装对应版本。插件设备选择 CUDA。CPU 可以选择 CPU，运行速度取决于硬件。

在插件中点击「测试语音合成」，成功后点击「播放音频」。具体模型参数参见 [Qwen3-TTS 官方说明](https://github.com/QwenLM/Qwen3-TTS)。
