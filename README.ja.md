<p align="center">
  <img src="assets/aplomb.png" width="96" alt="Aplomb アイコン">
</p>

<h1 align="center">Aplomb</h1>

<p align="center">
  <b>Windows 向けピクセル精度ウィンドウ中央配置ツール</b><br>
  <sub>3 つのグローバルショートカット · DWM 可視枠補正 · サムネイルピッカー · 精密自動中央配置 · タスクトレイ常駐</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.2.3-blue?style=flat-square" alt="バージョン 1.2.3">
  <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows" alt="Windows">
  <img src="https://img.shields.io/badge/framework-PySide6-41CD52?style=flat-square&logo=qt" alt="PySide6">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT ライセンス">
</p>

<p align="center">
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <a href="./README.en.md">English</a>
  &nbsp;·&nbsp;
  <strong>日本語</strong>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
</p>

## 概要

**Aplomb** には「落ち着き」と「鉛直（正確な位置合わせ）」という二つの意味があります。このツールも同じ姿勢で作られています——静かに待機し、ウィンドウを本来あるべき場所へ正確に収めます。

Aplomb はシステムトレイに常駐し、任意に設定できる 3 つのグローバルショートカットでウィンドウを中央に配置します。複数ウィンドウを一括整理できるサムネイルピッカー、メインウィンドウのみを厳密判定する自動中央配置ルール、無視リスト、ライト/ダークテーマを備えています。待機中はウィンドウ一覧をポーリングせず、ユーザー単位インストーラーのため管理者権限も不要です。

![Aplomb ダークモード設定画面](screenshots/general-dark.png)

## なぜ新しいウィンドウ中央配置ツールを作ったのか？

Windows では、`GetWindowRect` が返す矩形に Desktop Window Manager（DWM）の不可視シャドウ枠が含まれます。この矩形をそのまま中央へ配置すると、見た目上のウィンドウは数ピクセル左上にずれてしまいます。

Aplomb は `DWMWA_EXTENDED_FRAME_BOUNDS` から実際の可視枠を取得し、可視枠基準で中央合わせしたうえでシャドウ分のオフセットを補正します。これにより再現性の高いピクセル精度の中央配置を実現します。比較のため設定画面からこの補正をオフにすることもできます。

## 主な機能

- **3 つのシンプルな操作**：アクティブウィンドウを中央へ、選択したウィンドウを中央へ、対象ウィンドウを一括中央配置。
- **管理者ウィンドウへのオンデマンド対応**：通常ウィンドウは常に非管理者プロセスで直接処理します。実行中に初めて手動操作が権限境界でブロックされた場合のみ UAC を一度要求し、その後は終了まで中央配置専用のセッション補助プロセスを再利用します。自動中央配置ルールがバックグラウンドで UAC を出すことはありません。
- **精密な自動中央配置**：ルールは実行ファイルのフルパス・ウィンドウクラス・安定したウィンドウ構造シグネチャで照合され、同一プロセス内の別機能ウィンドウや通知を誤操作しません。ウィンドウ表示後の初期配置が落ち着いたタイミングで一度だけ中央配置し、その後の移動操作には干渉しません。イベント駆動（`SetWinEventHook`）で待機時ポーリングゼロ。自動登録は独立スイッチかつ既定オフです。
- **既定ではショートカット未割り当て**：設定で記録しない限りグローバルキーを占有せず、いつでもクリア可能です。
- **サムネイルピッカー**：カーソルのあるモニターの作業領域中央に表示され、タイトル／プロセス名での絞り込み、キーボード操作、`Ctrl`＋クリックによる複数選択に対応します。
- **マルチモニター対応**：各ウィンドウが現在所属しているディスプレイの中央に配置されます。
- **状態安全な挙動**：フルスクリーン、シェル、無視対象、応答なしウィンドウはスキップ。一括操作では最小化／最大化ウィンドウも除外し、個別選択時のみ安全に復元位置（`rcNormalPosition`）を更新して現在状態を維持します。
- **プログラムリスト**：無視リストは実行ファイル単位で管理可能。自動中央配置ルールは現在開いている標準メインウィンドウからのみ登録でき、同プロセス通知の誤検知を防ぎます。
- **システム / ライト / ダークテーマ**：フラット配色・細い枠線・控えめな角丸による節度ある UI。
- **低待機負荷**：ホットキー駆動のみで継続ポーリングを行いません。

## ピッカーの使い方

- そのまま文字入力するだけでウィンドウタイトルまたはプロセス名で絞り込めます。
- 矢印キーで移動、`Enter` で中央配置、`Esc` でキャンセルし元のウィンドウへフォーカスを戻します。
- `Ctrl` キーを押しながらクリックすると複数選択して一括中央配置できます。

![Aplomb ウィンドウピッカー](screenshots/picker-dark.png)

## インストール

### インストーラー版

[Releases](../../releases) から `Aplomb-Setup-1.2.3.exe` をダウンロードします。

- `%LOCALAPPDATA%\Programs\Aplomb` へ UAC 不要でインストール（管理者ウィンドウ手動配置時のみオンデマンド昇格）。
- デスクトップショートカット作成およびサインイン時自動起動に対応。
- スタートメニューと Windows のアンインストール一覧へ自動登録。
- アンインストール時も `%APPDATA%\Aplomb` 内の設定を保持します。

### ポータブル版

`Aplomb-1.2.3-portable.zip` を展開し、`Aplomb.exe` を実行します。

設定は同じフォルダ内の `data\` に保存されます。`portable.txt` を削除すると `%APPDATA%\Aplomb` へ切り替わります。

### ソースから実行

要件：Windows 10 または 11、Python 3.10 以上。

```powershell
git clone https://github.com/StarsofDeduce/Aplomb.git
cd Aplomb
python -m pip install -r requirements.txt
python main.py
```

## 設定ファイル

- インストール版：`%APPDATA%\Aplomb\config.json`
- ポータブル版：`<アプリフォルダ>\data\config.json`

```json
{
  "hotkey_center_current": "",
  "hotkey_center_select": "",
  "hotkey_center_all": "",
  "autostart": false,
  "show_notifications": true,
  "pixel_perfect": true,
  "theme": "system",
  "picker_thumbnails": true,
  "ignore_list": [],
  "remember_centered": true,
  "remember_after_manual_center": false,
  "remember_rules": [],
  "remembered_apps": []
}
```

1.1.x からのアップグレード時、exe 名のみの旧 `remembered_apps` は安全にメインウィンドウと通知を区別できないため一度だけクリアされます。現在開いているメインウィンドウから精密ルールを再登録してください。

## ビルド

```powershell
python -m pip install -r requirements-dev.txt
python build.py            # exe + ポータブル版 + インストーラー
python build.py exe        # exe のみ
python build.py portable   # ポータブル版のみ
python build.py setup      # インストーラーのみ
```

成果物は `dist/` に出力されます。

`requirements.txt` と `requirements-dev.txt` はハッシュ固定された依存ロックファイルです。更新時は対応する `.in` を編集して再生成してください：

```powershell
python -m pip install pip-tools
pip-compile --allow-unsafe --generate-hashes --strip-extras -o requirements.txt requirements.in
pip-compile --allow-unsafe --generate-hashes --strip-extras -o requirements-dev.txt requirements-dev.in
```

インストーラーは [NSIS](https://nsis.sourceforge.io/) を使用します。`.tools/nsis/` へ展開するか環境変数で指定してください：

```powershell
$env:NSIS_MAKENSIS = "C:/Program Files (x86)/NSIS/makensis.exe"
python build.py setup
```

## スクリーンショット

| ホットキー設定 | ライトテーマ |
| :--- | :--- |
| ![ホットキー設定](screenshots/hotkeys-dark.png) | ![ライトテーマ](screenshots/general-light.png) |

| プログラムリスト | 開いているウィンドウから選択 |
| :--- | :--- |
| ![プログラムリスト](screenshots/lists-dark.png) | ![ウィンドウ選択](screenshots/chooser-dark.png) |

## プロジェクト構成

```text
Aplomb/
├── app/
│   ├── win32api.py           # ctypes 定義と安全な Win32 ラッパー
│   ├── windows.py            # ウィンドウ列挙・フィルタ・中央配置ロジック
│   ├── elevated.py           # セッション再利用型オンデマンド昇格補助プロセス
│   ├── remember.py           # イベント駆動の精密自動中央配置ルール
│   ├── hotkeys.py            # RegisterHotKey とネイティブイベントフィルタ
│   ├── thumbnails.py         # PrintWindow サムネイル取得
│   ├── icons.py              # アプリアイコン読み込み・キャッシュ
│   ├── config.py             # 原子的 JSON 設定とポータブルモード
│   ├── autostart.py          # ユーザー単位 HKCU Run 自動起動
│   └── ui/                   # 設定・ピッカー・トレイ・テーマ・ウィジェット
├── installer/                # NSIS スクリプトとインストーラー画像
├── assets/                   # 実行時アイコン・画像
├── design/                   # アイコン元データ
├── screenshots/
├── tools/                    # テスト・スモークチェック・ビルド補助
├── main.py
├── build.py
├── requirements.in
├── requirements.txt
├── requirements-dev.in
└── requirements-dev.txt
```

## 開発セルフチェック

```powershell
python tools/selftest.py    # 中央配置精度・ホットキー・自ウィンドウ除外検証
python tools/ui_smoke.py    # 設定画面とピッカーの対話チェック
python tools/e2e.py         # 実プロセスでのホットキー→中央配置 E2E（スクショ付き）
python tools/hang_probe.py  # 起動時間と UI スレッド応答性計測
```

## 実装メモ

- 毎回最新のウィンドウ矩形を再取得し、キャッシュ再利用による連続配置時のズレを防止しています。
- 最小化／最大化ウィンドウを勝手に復元せず、`GetWindowPlacement` の `rcNormalPosition` のみ更新して現在表示状態を維持します（最小化時の `(-32000, -32000)` も回避）。
- フルスクリーンウィンドウは常にスキップし、最大化／復元ショートカットは一切送信しません。
- 位置移動は `SWP_NOSIZE` を指定し、対象アプリへ不要な `WM_SIZE` を送りません。
- シャドウ補正量には安全上限を設け、`GetWindowRect` と DWM 枠が大きく乖離する場合（DPI 仮想化等）は通常矩形の中央配置へフォールバックします。
- ウィンドウ生成前にプロセス自身で Per-Monitor-V2 DPI 対応を宣言し、物理ピクセル座標を契約として保証しています。
- 精密自動中央配置はウィンドウ作成／表示／破棄イベントを監視し、表示後の矩形安定を短時間確認して 1 回だけ移動します（以後の位置調整には介入しません）。
- 設定画面のレイアウトヒントは固定ウィンドウ可視域以下に抑え、ドラッグ時の Qt ウィンドウ拡張フリーズを防止しています。
- `IsHungAppWindow` 確認後に `SendMessageTimeout` でタイトル取得するため、応答なしアプリでピッカーが固まりません。
- Qt ネイティブ `WM_HOTKEY` の重複通知を ID・タイムスタンプで除去し、ピッカー終了時に GDI リソースと遅延削除キューを明示解放しています。

1080p デスクトップ・7 ウィンドウ開放時の実測メモリ：

| 状態 | メモリ使用量 |
| :--- | :--- |
| PySide6 トレイ基準値 | 46.8 MB |
| Aplomb トレイ待機 | 50.9 MB |
| 設定ウィンドウ表示中 | 約 70 MB |
| サムネイル付きピッカー表示中 | 約 80 MB |
| ピッカー 14 回開閉後 | 76.7 MB（安定） |

## 既知の制限

- Windows 10 および 11 専用です。
- 排他フルスクリーンウィンドウは意図的に移動対象外としています。
- 新規ウィンドウの初期配置完了を最大約 0.8 秒待機します。それより後に独自位置を復元する一部アプリでは手動ショートカットをご利用ください。
- 一部の Electron やハードウェアアクセラレーションウィンドウは `PrintWindow` で取得できず、ピッカーではアプリアイコンで代替表示します。
- インストール版とポータブル版の同時起動は避けてください（単一インスタンスロックにより既存プロセスへ転送されます）。
- トレイアイコンの濃紺側は暗いタスクバー上の 16px 表示でコントラストがやや控えめです。

## ライセンス

[MIT](LICENSE)
