# GeminiWorkProject アクセス・実行権限 構成比較と提案

作成日: 2026-12-11  
対象環境: Windows 11 / Antigravity / ESP32 開発（`C:\GeminiWorkProject` ＋ `C:\Tools`）

---

## 1. 目的と前提要件

- **やりたいこと**: ESP32 などのソフトウェア開発（コード編集・ビルド・実機書き込み・シリアル確認）を行う
- **守りたい境界**:
  1. 所定フォルダ外（例: `C:\Users\<メインユーザー>` 等の個人ファイル、別プロジェクト）への読み書きを防ぐ
  2. エージェントが実行するコマンド・ツール・ビルド処理による外部ネットワークアクセスを防ぐ
  3. 別の Windows PC にも展開しやすい構成にする

---

## 2. 現状と 2 つの改善案の比較

現在の構成（**パターン 0: 現状**）の上に、対策レベルの異なる **パターン 1** と **パターン 2** を並べて比較します。

| 比較項目 | パターン 0: 現在の構成（現状） | パターン 1: 1人運用＋Antigravity ポリシー強化（推奨・軽量） | パターン 2: 専用ユーザー＋NTFS ACL＋サンドボックス併用（最高強度） |
|---|---|---|---|
| **Windows 実行ユーザー** | メインユーザー（`<メインユーザー>`） | メインユーザー（`<メインユーザー>`） | **専用標準ユーザー**（例: `gemini_user`、Administrators 非所属） |
| **フォルダ NTFS ACL** | 継承のまま（`Authenticated Users:(M)` あり） | 継承のまま（または個人運用） | **継承解除・最小権限**<br>・`esp_projects` / `logs` / `docs` のみ `M`<br>・`C:\Tools`・`C:\GeminiWorkProject` 直下は `RX`<br>・`C:\Users\<メインユーザー>` 等は明示的 `Deny` |
| **Antigravity サンドボックス** | Standard Sandbox（`Low Mandatory Level`）使用。ただし `C:\Tools` 実行時に `BypassSandbox: true` を承認 | **Terminal Sandbox = ON**（原則 `BypassSandbox` を使わない運用） | **Terminal Sandbox = ON** |
| **Antigravity ポリシー設定** | ワークスペース外ファイル読取・編集やネット設定が未制限の状態 | ・**Non-Workspace File Access = `deny`**<br>・**Internet Access Policy = `deny`**<br>・**Tool Execution Policy = `request-review` / `strict`** | ・**Non-Workspace File Access = `deny`**<br>・**Internet Access Policy = `deny`**<br>・**Tool Execution Policy = `request-review` / `strict`** |
| **所定フォルダ外ファイル遮断** | **△ 弱い**<br>・通常コマンドは遮断される<br>・`read_file` / `edit_file` 等はメインユーザー権限でワークスペース外に到達可<br>・`BypassSandbox` 承認コマンドも到達可 | **○ 実用レベル（ソフト境界）**<br>・ファイル操作ツールも含めワークスペース外を `deny`<br>・`BypassSandbox` を使う作業を人間側に分離すれば実質遮断<br>・※ 本人権限のため設定依存 | **◎ 最強（OS ハード境界）**<br>・仮に `BypassSandbox` やビルドスクリプト（`CMakeLists.txt` 等）が暴走しても、OS が `C:\Users\<メインユーザー>` 等へのアクセスを確実に拒否 |
| **ネットワーク遮断** | **△ 部分的**<br>・通常コマンドは Sandbox で遮断<br>・`BypassSandbox` 承認時はネット可<br>・Web 検索系ツールは未制限 | **○〜◎**<br>・Terminal Sandbox でコマンドのネット通信を遮断<br>・`Internet Access Policy = deny` でエージェントの通信を遮断<br>・ビルドを人間側へ分離すれば抜けない | **○〜◎**<br>・NTFS ACL 単体では通信を止められないため、パターン 1 と同じく **Terminal Sandbox ＋ `Internet Access Policy = deny`** で遮断（※） |
| **ESP32 ビルド・COM 書き込みの運用** | `C:\Tools` がワークスペース外のため、ビルドのたびに `BypassSandbox: true` の承認が必要 | **案 A**: ソース編集は Antigravity、ビルド・`flash`・`monitor` は人間が別ターミナルで実行<br>**案 B**: `idf.py` 等を承認時のみ実行（内容確認必須） | `C:\Tools` に `RX` を付けて専用ユーザー側でビルド・書き込みを実行可能（ただし Antigravity 自体を標準ユーザーから起動できる配置が必要） |
| **別 PC への展開・保守コスト** | 低い | **低い**（別 PC でも設定適用だけで再現可能） | **高い**（ユーザー作成・ACL 設定・IDE/Antigravity の全ユーザー配置が必要） |

> ※ **ネットワーク遮断に関する重要な補足**: Antigravity 本体は Gemini API と通信して動作するため、Windows ファイアウォール等で専用ユーザーの全通信を全面遮断すると Antigravity 自体が動かなくなります。コマンドやエージェントの通信だけを止める目的では、OS ユーザー全面遮断よりも **Terminal Sandbox ＋ Antigravity の `Internet Access Policy = deny`** が適合します。

---

## 3. 各構成の具体的なポイントと注意点

### パターン 0（現在の構成）の実測状況
本環境での確認（`whoami` / `icacls` / 実コマンド実行）で確認できた現状は次のとおりです。
- **実行ユーザー**: `<PC名>\<メインユーザー>`（通常コマンドは `Mandatory Label\Low Mandatory Level` のサンドボックスで動作）
- **NTFS ACL**: `C:\GeminiWorkProject`、`C:\Tools`、`C:\GithubClone` はいずれも親からの継承 ACL で `NT AUTHORITY\Authenticated Users:(M)` が付与されている（`C:\ClaudeWorkProject` のような `claude_user` 隔離は未適用）
- **現状のギャップ**:
  1. `C:\Tools`（`esp-idf` / `esp-idf-tools`）がワークスペース外にあるため、ESP32 のビルド時に `BypassSandbox: true` の承認が必要になる
  2. ファイル操作ツール（`read_file` / `edit_file` / `write_file`）は Terminal Sandbox の外（ホスト側のメインユーザー権限）で動くため、現時点では `C:\ClaudeWorkProject` の読み取りや `C:\Tools\esp-idf-tools\idf-env.json` の編集が可能だった

---

### パターン 1（1人運用＋Antigravity ポリシー強化）の推奨運用
「手軽さと安全性のバランス」を重視する場合の現実解です。

1. **Antigravity の Global / Project 設定を厳格化**:
   - `Terminal Sandbox`: 有効
   - `Non-Workspace File Access`: `deny`
   - `Internet Access Policy`: `deny`
   - `Tool Execution Policy`: `request-review` または `strict`
2. **`BypassSandbox` の抜け穴対策（ESP32 開発）**:
   - `idf.py build` は内部で `CMakeLists.txt` や Python スクリプトを実行するため、`BypassSandbox: true` で動かすとビルドスクリプトがメインユーザーの全権限・ネットワークを得てしまいます。
   - **推奨**: コード生成・設計・レビュー・ユニットテスト（純粋な解析）は `C:\GeminiWorkProject` 内で Antigravity に任せ、**`idf.py build` / `flash` / `monitor` は人間が通常の PowerShell ターミナルで実行して、失敗ログだけを `C:\GeminiWorkProject\logs\` に渡す**（または外部コンポーネント `idf_component.yml` の追加・`CMakeLists.txt` 変更が無いことを確認した上で承認する）。

---

### パターン 2（専用ユーザー＋NTFS ACL＋サンドボックス併用）の導入条件
「AI の設定ミスや `BypassSandbox` を含め、**OS レベルで絶対に `C:\Users\<メインユーザー>` 等へ触れさせない**」ことが必須な場合の構成です。

1. **専用標準ユーザーの作成と ACL 設計**（`C:\ClaudeWorkProject\scripts\setup\setup_admin.ps1` を参考）:
   - 標準ユーザー（例: `gemini_user`）を作成（`Administrators` には入れない）
   - `C:\GeminiWorkProject` と `C:\Tools` の継承を切り、以下を設定:
     - `C:\GeminiWorkProject`: `gemini_user:(OI)(CI)RX`（`esp_projects`・`logs`・`docs` のみ `M`）
     - `C:\Tools`: `gemini_user:(OI)(CI)RX`（ビルドツールは読取・実行のみ、改ざん不可）
     - `C:\Users\<メインユーザー>` 等: `gemini_user:(OI)(CI)F` を **明示的 `Deny`**
2. **Antigravity のインストール先・起動確認**:
   - Antigravity 本体および必要なランタイムが、`C:\Users\<メインユーザー>` 配下ではなく標準ユーザー `gemini_user` から起動・実行できること（全ユーザー向けパス、または `gemini_user` 自身への導入）を事前に確認する必要があります。
3. **Antigravity 側のポリシーも併用**:
   - ACL だけでは通信を止められないため、パターン 1 と同様に `Terminal Sandbox`・`Non-Workspace File Access = deny`・`Internet Access Policy = deny` を設定します。

---

## 4. 選び方の目安

- **別 PC 展開のしやすさ・開発テンポを優先しつつ AI の誤アクセスを防ぎたい** → **パターン 1**
- **ビルドスクリプト経由の任意コード実行も含めて OS レベルで完全に隔離したい** → **パターン 2**

まずは **パターン 1** で Antigravity の設定（`Non-Workspace File Access = deny` / `Internet Access Policy = deny` / ビルド分離）を適用して運用性を試し、より強い OS 隔離が必要になった段階で **パターン 2** へ移行する段階的アプローチが最も無理がありません。

---

## 5. 会社用 PC（機密情報・他開発環境が同居）での推奨構成と注意点

ユーザーフォルダ配下（特にデスクトップ配下）に機密情報があり、`C:` ドライブ直下にもユーザーに依存しない他の開発環境が入っている会社用 PC では、**パターン 2（専用標準ユーザー＋NTFS ACL＋サンドボックス/ポリシー併用）** を推奨します。

### 推奨理由と必須対策

1. **ユーザーフォルダ配下（デスクトップ等）の保護**
   - パターン 1（メインユーザーのまま設定で制限）では、ファイル操作ツールや `BypassSandbox: true` で実行されたビルド処理が OS 上は本人権限で動作するため、設定漏れやビルドスクリプト経由のアクセスを完全には防げません。
   - 専用標準ユーザー（例: `gemini_user`）を作成し、`C:\Users\<メインユーザー>` に対して **明示的 `Deny`** を付与することで、OS レベルで確実に遮断できます。

2. **【重要】`C:` 直下の他開発環境は「専用ユーザー作成だけ」では守れない**
   - Windows では `C:` 直下に作成したフォルダの多くが親からの継承 ACL により **`NT AUTHORITY\Authenticated Users:(M)`（変更＝読み書き・削除可）** を持っています。
   - そのため、標準ユーザーを分けただけでは **`C:` 直下の他の開発環境を専用ユーザーから読み書き・改変できてしまいます**。
   - 会社用 PC では、保護したい `C:` 直下の他開発環境フォルダに対しても必ず以下のいずれかを設定してください。
     - 専用ユーザーへの明示的 `Deny` を追加（例: `icacls C:\<他の開発環境> /deny "gemini_user:(OI)(CI)F"`）
     - または該当フォルダの継承を解除し、`Authenticated Users` を外して利用するユーザー／グループのみに権限を絞る

3. **ネットワーク対策の併用**
   - NTFS ACL だけでは社内 LAN やインターネットへの送信は止められないため、Antigravity 側で **`Terminal Sandbox = ON`**・**`Non-Workspace File Access = deny`**・**`Internet Access Policy = deny`** を必ず併用します。

4. **会社の管理ポリシーでユーザー作成や ACL 変更ができない場合**
   - MDM や社内規程でローカル標準ユーザーの作成・`icacls` 変更が制限されている場合は、機密情報や他環境と同居させず **開発専用の隔離環境（VM や別端末）** に分離することを推奨します。
   - やむを得ず同一環境で進める場合は、**パターン 1** を適用した上で、ビルド・書き込みコマンドを Antigravity に実行させず人間が別ターミナルで実行する運用に限定してください。
