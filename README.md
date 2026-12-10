# GeminiWorkProject

Antigravity（Gemini）を用いたソフトウェア開発の土台リポジトリ（Windows 11 環境向け）。
重い開発ツール群・SDK は `C:\Tools` に分離配置し、`C:\GeminiWorkProject` には開発プロジェクトと設定・ドキュメントの土台を置く構成としています。

## ディレクトリ構成

```text
C:\GeminiWorkProject\          # 本リポジトリ（ワークスペースルート）
├─ .gitignore                  # esp_projects/ 配下・ビルド成果物・ログ等を除外
├─ README.md                   # 本手順書
├─ esp_projects\               # ESP-IDF プロジェクト置き場（配下は GitHub 管理対象外）
│  └─ .gitkeep
└─ logs\                       # 作業・ビルドログ置き場（.gitkeep 以外は GitHub 管理対象外）
   └─ .gitkeep

C:\Tools\                      # リポジトリ外に配置するツール・SDK（別 PC では新規構築またはコピー）
├─ esp-idf\                    # ESP-IDF v6.0.2 本体
├─ esp-idf-tools\              # ツールチェーン・Python 仮想環境
└─ scripts\                    # 補助スクリプト（idf_env.ps1 等）
```

> **運用方針**: `esp_projects\` 配下の各案件プロジェクトは本リポジトリにはコミットしません（必要に応じてプロジェクト個別の管理、またはローカル運用とします）。

---

## 新しい PC での環境構築手順（ESP32 環境のケース）

別 PC で土台から ESP32 向け開発環境を立ち上げる手順です。

### 1. OS・基本ソフトの準備

1. **Windows ロングパスの有効化（管理者 PowerShell）**
   ツールチェーンのヘッダパスが 260 文字を超えて `bits/os_defines.h` 等が見つからないエラーを防ぐため必須です（設定後は必要に応じて PC を再起動）。
   ```powershell
   Set-ItemProperty HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem -Name LongPathsEnabled -Value 1 -Type DWord
   ```
2. **PowerShell スクリプト実行許可（通常 PowerShell）**
   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
   ```
3. **Python 3.12（64-bit）のインストール**
   - python.org の Windows installer（64-bit）を使用
   - 「Customize installation」→「Install Python 3.12 for all users」を選択し、`C:\Program Files\Python312` にインストールする（「Add Python to environment variables」は不要）
   - 確認:
     ```powershell
     & "C:\Program Files\Python312\python.exe" --version
     ```
4. **Git / Sourcetree の準備**
   - Git for Windows（または Sourcetree 同梱の Git）を用意する

---

### 2. 土台リポジトリの取得

```powershell
git clone <このリポジトリのURL> C:\GeminiWorkProject
```

---

### 3. `C:\Tools` への ESP-IDF 環境の構築

別 PC の状況に合わせて **方法 A（新規ダウンロード構築）** または **方法 B（構築済み PC からコピー）** のいずれかを行います。

#### 方法 A: インターネット経由で新規構築する場合

1. **ESP-IDF v6.0.2 を `C:\Tools\esp-idf` へ取得**
   ```powershell
   New-Item -ItemType Directory -Force -Path C:\Tools | Out-Null
   git clone -b v6.0.2 --depth 1 --recursive --shallow-submodules https://github.com/espressif/esp-idf.git C:\Tools\esp-idf
   ```
2. **ESP32 用ツールチェーンと Python 仮想環境を導入**
   （ESP32-P4 も併用する場合は `--targets=esp32,esp32p4` のようにカンマ区切りで指定します）
   ```powershell
   $env:IDF_PATH = "C:\Tools\esp-idf"
   $env:IDF_TOOLS_PATH = "C:\Tools\esp-idf-tools"
   & "C:\Program Files\Python312\python.exe" C:\Tools\esp-idf\tools\idf_tools.py install --targets=esp32 required
   & "C:\Program Files\Python312\python.exe" C:\Tools\esp-idf\tools\idf_tools.py install-python-env --features=core,mcp
   ```

#### 方法 B: 構築済み PC から `C:\Tools` へコピーして移行する場合

1. 構築済み PC から `esp-idf\`・`esp-idf-tools\`（`dist\` は除外可）・必要なら `scripts\` を新しい PC の `C:\Tools\` にコピーする。
   ```powershell
   # 例: 外付けドライブ E:\Tools からコピーする場合
   robocopy E:\Tools\esp-idf C:\Tools\esp-idf /E /MT:8 /R:1 /W:1
   robocopy E:\Tools\esp-idf-tools C:\Tools\esp-idf-tools /E /MT:8 /XD dist /R:1 /W:1
   ```
2. **`C:\Tools\esp-idf-tools\idf-env.json` のパスを書き換える（重要）**
   別パス（例: `C:\ClaudeWorkProject\esp-idf`）からコピーした場合、`idf-env.json` に古いパスが残っていると `export.ps1` / `activate.py` がインストール済みターゲットを認識できず、`ERROR: tool dfu-util has no installed versions` で失敗します。
   `C:\Tools\esp-idf-tools\idf-env.json` のキーと `"path"` を `C:\Tools\esp-idf` に合わせて更新してください。
   ```json
   {
       "idfInstalled": {
           "C:\\Tools\\esp-idf-v6.0": {
               "version": "6.0",
               "path": "C:\\Tools\\esp-idf",
               "features": [
                   "core",
                   "mcp"
               ],
               "targets": [
                   "esp32"
               ]
           }
       }
   }
   ```
   ※ `esp32p4` 等のツールも入っている場合は `"targets"` に併記してください。

---

### 4. ESP32 プロジェクトのビルド・書き込み確認手順

1. **プロジェクトを `C:\GeminiWorkProject\esp_projects\<project>` に配置**
   `sdkconfig.defaults` の例（ESP32 / フラッシュ 16MB 搭載機、例: M5Stack Basic V2.7 の場合）:
   ```ini
   CONFIG_IDF_TARGET="esp32"
   CONFIG_ESPTOOLPY_FLASHSIZE_16MB=y
   ```
2. **ESP-IDF 環境を有効化してターゲット設定・ビルド**
   - `C:\Tools\scripts\idf_env.ps1` がある場合（既定値が `esp32p4` のため `$env:IDF_TARGET` を上書きして実行）:
     ```powershell
     . C:\Tools\scripts\idf_env.ps1
     $env:IDF_TARGET = "esp32"
     python C:\Tools\esp-idf\tools\idf.py -C C:\GeminiWorkProject\esp_projects\<project> set-target esp32
     python C:\Tools\esp-idf\tools\idf.py -C C:\GeminiWorkProject\esp_projects\<project> build
     ```
   - `idf_env.ps1` を使わず直接有効化する場合:
     ```powershell
     $env:IDF_PATH = "C:\Tools\esp-idf"
     $env:IDF_TOOLS_PATH = "C:\Tools\esp-idf-tools"
     $env:IDF_TARGET = "esp32"
     $env:PATH = "C:\Tools\esp-idf-tools\python_env\idf6.0_py3.12_env\Scripts;C:\Program Files\Python312;" + $env:PATH
     . C:\Tools\esp-idf\export.ps1
     python C:\Tools\esp-idf\tools\idf.py -C C:\GeminiWorkProject\esp_projects\<project> set-target esp32
     python C:\Tools\esp-idf\tools\idf.py -C C:\GeminiWorkProject\esp_projects\<project> build
     ```
   `Project build complete.` が表示されればビルド成功です（2回目以降は `set-target` は不要で `build` のみで可）。
3. **実機への書き込みとシリアルモニタ確認**
   USB 接続した COM ポート（デバイスマネージャーで確認、例: `COM4`）を指定して実行します。
   ```powershell
   python C:\Tools\esp-idf\tools\idf.py -C C:\GeminiWorkProject\esp_projects\<project> -p COM4 flash
   python C:\Tools\esp-idf\tools\idf.py -C C:\GeminiWorkProject\esp_projects\<project> -p COM4 monitor
   ```
   ※ Windows のストアエイリアス（WindowsApps のダミー `python.exe`）が先に見つかる場合は、上記のように venv 内の `Scripts` と `C:\Program Files\Python312` を `PATH` の先頭に追加したうえで実行してください。

---

## 補足・トラブルシューティング

| 症状 | 原因と対処 |
|---|---|
| `export.ps1` 実行時に `dfu-util has no installed versions` | `C:\Tools\esp-idf-tools\idf-env.json` の `path` / キーが現在の `C:\Tools\esp-idf` と一致していない。方法 B-2 を確認 |
| `bits/os_defines.h: No such file` でビルド失敗 | Windows のロングパス設定が無効。手順 1-1 を実行（必要に応じて再起動） |
| `IDF_TARGET environment variable is set to ... while sdkconfig has ...` | `$env:IDF_TARGET` と `sdkconfig` のターゲット不一致。`$env:IDF_TARGET = "esp32"` を設定するか `set-target` をやり直す |
| 別のターゲット（ESP32-P4 rev v1.3 等）を使う場合 | 対象ターゲットのツールチェーンを導入し、`sdkconfig.defaults` にそのボード向け設定（例: `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` 等）を記載する |
