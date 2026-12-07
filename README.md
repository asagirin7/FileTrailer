# FileTrailer

Mac 用のファイラー(Finder の代わりに使うアプリ)です。いまは無料のベータです。
A file manager for the Mac — an alternative to Finder. Currently a free beta. [English below](#english)

![タブを左右に分け、右側にプレビューを出したところ](screenshots/split-ja.png)

## できること

- **タブと左右に分けた一覧**: 1 つのウィンドウでタブを並べ、タブの中を左右に分けて行き来できます。お気に入りはそのままタブとして開けます
- **リスト・アイコン・カラム表示**と、右側のプレビュー
- **パスを打つ欄**: パスでも名前だけでも打って移動できます。開いたフォルダの履歴も出ます
- **検索**: ファイル名と、ファイルの中身を検索できます
- **ディスクのページ**: どのフォルダが場所を取っているか、最近何が増えたかを図で見られます
- **圧縮ファイルの中を開く**: zip などを解凍せずに中を見て、取り出せます
- **Git の状態の印**: リポジトリの中では、変更のあるファイルに印が付きます
- **コマンドパレット(⌘K)**: メニューの操作を名前で探して実行できます
- **`ft` コマンド**: ターミナルで `ft` と打つと現在のフォルダを、`ft <パス>` でその場所を開きます

![コマンドパレットで「たぶ」と打ち、タブの操作を探しているところ](screenshots/palette-ja.png)

![zip を解凍せずに開き、中のフォルダを展開したところ](screenshots/archive-ja.png)

![ディスクのページ。空き容量の推移、フォルダごとの内訳、変化の大きい箇所](screenshots/disk-ja.png)

## 動く環境

macOS 27 以降(Apple シリコンの Mac)

## 入れ方

1. [Releases](../../releases/latest) から `FileTrailer-<バージョン>.dmg` をダウンロードします
2. dmg を開き、FileTrailer を「アプリケーション」フォルダへドラッグします

Apple の公証を受けているので、そのまま開けます。すべての場所を表示するには、システム設定の「プライバシーとセキュリティ」→「フルディスクアクセス」で FileTrailer を許可してください(アプリの中から案内します)。

## 更新

「FileTrailer」メニューの「アップデートを確認…」から新しいバージョンを入れられます。自動で確認するかどうかは設定の「アップデート」で選べます。

## 不具合・要望

[Issues](../../issues) へどうぞ。macOS のバージョンと、何をしたらどうなったかを書いてもらえると助かります。

## 応援

気に入ったら [GitHub Sponsors](https://github.com/sponsors/asagirin7) で応援してもらえるとうれしいです。

## このリポジトリについて

配布用のリポジトリです。ソースコードは置いていません。

---

## English

![A tab split into two panes, with the preview on the right](screenshots/split-en.png)

### Features

- **Tabs and split panes**: tabs in one window, each tab can be split left and right. Favorites open as tabs
- **List, icon and column views** with a preview pane
- **Path field**: type a path or just a name to go there, with a history of folders you opened
- **Search** by file name and by file contents
- **Disk page**: see which folders take up space and what grew recently
- **Browse archives** such as zip without extracting them
- **Git status marks** on changed files inside repositories
- **Command palette (⌘K)**: find and run menu commands by name
- **`ft` command**: type `ft` in Terminal to open the current folder, or `ft <path>` to open that location

![The command palette searching for tab commands](screenshots/palette-en.png)

![A zip archive opened without extracting it](screenshots/archive-en.png)

![The Disk page: free space over time, usage by folder, and the biggest changes](screenshots/disk-en.png)

### Requirements

macOS 27 or later (Mac with Apple silicon)

### Install

1. Download `FileTrailer-<version>.dmg` from [Releases](../../releases/latest)
2. Open the dmg and drag FileTrailer into the Applications folder

The app is notarized by Apple. To see every location, allow FileTrailer in System Settings → Privacy & Security → Full Disk Access (the app guides you there).

### Updates

Use “Check for Updates…” in the FileTrailer menu. You can turn automatic checks on or off in Settings → Updates.

### Bugs and requests

Please open an [issue](../../issues) with your macOS version and what happened.

### Support

If you like it, you can support the project on [GitHub Sponsors](https://github.com/sponsors/asagirin7).

### About this repository

This repository is for distribution only. It contains no source code.
