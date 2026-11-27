# 本地语音模型

在「FastCM → 选项 → TTS 配置」可配置本地 Qwen3-TTS、云端服务或自定义 Python 脚本。Qwen3-TTS 的 CustomVoice 使用预设音色，Base 使用参考音频克隆音色，VoiceDesign 根据描述设计音色。0.6B 模型较小，1.7B 模型参数更多。

本地模型需要 Python 环境和模型文件。可在本地 TTS 或脚本模式中点击“复制安装提示词”，交给 Codex 或 WorkBuddy 安装后，再点击“粘贴生成的配置”。具体步骤和界面截图见 [快速安装](Quick-TTS-Setup)。

![本地 TTS 配置示例](https://raw.githubusercontent.com/wiki/jrz0213/FastCardMaker/images/tts-local-setup.png)

首次使用可参考 [快速安装](Quick-TTS-Setup) 或 [手动安装](Manual-TTS-Setup)。配置中选择 Python 可执行文件和模型目录，设置设备、音色及精度后，点击「测试语音合成」并播放。

字段来源选择对应 TTS 配置。留空语音模板时，插件朗读当前字段并在末尾插入音频。也可填写 `{{例句}}{{sound:例句}}`，或在单独字段填写 `{{sound:单词}}`。音频保存到 Anki 媒体目录。

脚本模式支持选择文件或粘贴代码。定义 `fastcm_tts(txt, path)`，将生成的 WAV 或 MP3 写入插件传入的绝对路径并返回该路径。脚本自己处理模型加载与合成。
