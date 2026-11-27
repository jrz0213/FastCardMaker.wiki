# FastCard Maker 利用ガイド

## インストール

Anki の「ツール → アドオン → アドオンを入手」で `962326418` を入力し、Anki を再起動します。

## AI の設定とカード作成

1. 「FastCM → オプション → AI 設定」を開き、サービス、API アドレス、API キー、モデルを設定して保存します。
2. ノートタイプとフィールド設定を選び、各フィールドのコンテンツソースとプロンプトを指定します。プロンプトには `{{フィールド名}}` を使用できます。
3. ブラウザーで少数のノートを選んで「選択項目を検索」を試し、結果を確認します。複数のノートには一括検索を使用できます。
4. 「AI 一括カード作成」ではテーマから内容を生成し、配置先と設定を確認してノートを作成できます。

## 辞書

「辞書管理」でローカル辞書またはオンライン辞書を有効にします。フィールドごとに辞書と取得項目を選択し、保存後に検索を実行します。

## 自動実行とバックアップ

「プラグイン設定 → 一般設定」で定期実行を有効にし、対象ノートタイプと間隔を選択します。開始前に表示されるカウントダウンから、すぐに実行するか今回をスキップできます。Anki を開いたままにしてください。

自動バックアップは選択して有効にできます。ローカル設定とメディア設定が異なる場合は、端末から上書きするか、メディアから同期するかを選びます。一般設定では手動の設定インポートとエクスポートも使用できます。

## 音声合成

「FastCM → オプション → TTS 設定」でローカル Qwen3-TTS、クラウドサービス、Python スクリプトを設定できます。フィールドのコンテンツソースに TTS を選びます。テンプレートを空欄にすると現在のフィールドを読み上げ、音声を末尾に追加します。`{{例文}}{{sound:例文}}` のように位置を指定することもできます。音声は Anki のメディアフォルダーに保存されます。

スクリプトモードでは `fastcm_tts(txt, path)` を定義し、指定された絶対パスに WAV または MP3 を書き込み、そのパスを返します。

## ローカル Qwen3-TTS の手動インストール

### Windows

1. [Python 3.12](https://www.python.org/downloads/) をインストールし、**Add Python to PATH** を選択します。
2. **Win + R** を押し、`powershell` と入力して Enter を押します。次のコマンドを順に実行します。

```powershell
mkdir "$env:USERPROFILE\fastcm-tts"
py -3.12 -m venv "$env:USERPROFILE\fastcm-tts\venv"
& "$env:USERPROFILE\fastcm-tts\venv\Scripts\python.exe" -m pip install -U pip
& "$env:USERPROFILE\fastcm-tts\venv\Scripts\python.exe" -m pip install qwen-tts
& "$env:USERPROFILE\fastcm-tts\venv\Scripts\python.exe" -c "import sys; print(sys.executable)"
```

3. 表示されたパスを「TTS 設定 → ローカル TTS → Python 実行ファイル」に入力します。

### macOS

1. [Python 3.12](https://www.python.org/downloads/macos/) をインストールします。
2. **Command + Space** を押し、「ターミナル」を検索して開きます。次を順に実行します。

```sh
mkdir -p "$HOME/fastcm-tts"
python3.12 -m venv "$HOME/fastcm-tts/venv"
"$HOME/fastcm-tts/venv/bin/python" -m pip install -U pip
"$HOME/fastcm-tts/venv/bin/python" -m pip install qwen-tts
"$HOME/fastcm-tts/venv/bin/python" -c "import sys; print(sys.executable)"
```

3. 表示されたパスを TTS 設定の Python 実行ファイル欄に入力します。

### Ubuntu

1. **Ctrl + Alt + T** でターミナルを開き、次を順に実行します。

```sh
sudo apt update
sudo apt install python3 python3-venv python3-pip
mkdir -p "$HOME/fastcm-tts"
python3 -m venv "$HOME/fastcm-tts/venv"
"$HOME/fastcm-tts/venv/bin/python" -m pip install -U pip
"$HOME/fastcm-tts/venv/bin/python" -m pip install qwen-tts
"$HOME/fastcm-tts/venv/bin/python" -c "import sys; print(sys.executable)"
```

2. 表示されたパスを TTS 設定の Python 実行ファイル欄に入力します。

### モデルの選択とテスト

モデルに `Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice`、音色に `Vivian` を入力します。初回実行時にモデルがダウンロードされます。ダウンロード済みの場合はモデルのローカルフォルダーを指定できます。Base モデルには参考音声とその文字起こしが必要です。NVIDIA GPU を使う場合は [PyTorch のインストールページ](https://pytorch.org/get-started/locally/) で環境に合うコマンドを確認し、この環境にインストールしてください。TTS 設定でデバイスを選び、音声合成をテストして再生します。[Qwen3-TTS 公式](https://github.com/QwenLM/Qwen3-TTS)
