# Motivnavi OS - penguins-eggs 設定

**眠っている2 in 1タブレットを、カーナビに。**

このリポジトリは、Motivnavi OS のライブISO作成とインストーラー（Calamares）用の penguins-eggs 設定一式です。
`/etc/penguins-eggs.d/` に配置して使います。

- 公式サイト: https://motivnavi.enoki.xyz
- 製作者: エノキ電気 ENOKI ELECTRONICS（https://enoki.xyz）
- GitHub: https://github.com/jikantoki
- お問い合わせ: info@enoki.xyz

## Motivnavi OS について

Motivnavi OS は、家で使われなくなった中古の2 in 1タブレットを、車載カーナビとして再利用するための Linux 派生OSです。

- Android Auto 対応（[Linux Auto](https://github.com/jikantoki/LinuxAuto)）
- 日本語タッチキーボード標準搭載（[Fcitx5 Osk Ja](https://github.com/jikantoki/fcitx5-osk-ja)）
- Bluetooth での音楽再生と通話（[Mediablue](https://github.com/jikantoki/mediablue)）
- インターネットラジオ（[Castify](https://github.com/jikantoki/castify)）
- YouTube のキャストとスマホ画面のミラーリング（[Motivnavi Cast](https://github.com/jikantoki/motivnavi-cast)）
- オービス警報（[レー探](https://github.com/jikantoki/linux-radar)）と、スマホの GPS の転送（[Motivnavi Link](https://github.com/jikantoki/motivnavi-link)）
- アプリのワンクリックアップデート（[Motivnavi Updater](https://github.com/jikantoki/motivnavi-updater)）と Surface 用ドライバーの導入（[Surface Driver Installer](https://github.com/jikantoki/surface-driver-installer)）
- はじめに開くスタートアプリ（[Motivnavi OSへようこそ](https://github.com/jikantoki/motivnavi-welcome)）
- 起動画面（[Motivnavi Plymouth](https://github.com/jikantoki/motivnavi-plymouth)）
- KDE Plasma 採用、大きめのUIとウィンドウ自動最大化

詳しくは [公式サイト](https://motivnavi.enoki.xyz) をご覧ください。

## ディレクトリ構成

```
.
├── custom.yaml                 # eggs の設定上書き（ISO名の接頭辞・圧縮方式・インストーラー）
├── custom.exclude.list         # ISOに含めないファイルの一覧
├── brain.d/                    # ISO作成・インストール処理の手順定義
│   ├── base.yaml.tmpl          # 全体の処理計画（polkit の提供元表示を Motivnavi OS に変更済み、スワップを 6GB に拡張、Chromium 初期設定、KDE Wallet 無効化、ログイン画面のスクリーンキーボード、初回ログイン時の画面拡大率）
│   ├── index.yaml              # ディストリビューション判定
│   └── modules/                # ディストリビューション別の処理
├── branding.default/
│   ├── applications/
│   │   └── install-system.desktop.tmpl   # デスクトップの「Motivnavi OS をインストール」
│   ├── artwork/
│   │   └── penguins-eggs.svg             # インストーラーのアイコン（中身は Motivnavi ロゴ）
│   ├── calamares/branding/
│   │   ├── branding.desc.tmpl            # Calamares のブランディング設定
│   │   ├── show.qml                      # インストール中のスライドショー（日本語・14枚）
│   │   ├── logo.png                      # 製品アイコン/ロゴ
│   │   ├── welcome.png                   # ようこそ画面のバナー
│   │   └── slide-background.png          # スライドショーの背景
│   └── livecd/
│       ├── isolinux.theme.cfg            # ISOLINUX メニューの配色
│       └── splash.png                    # ブートメニューの背景
├── branding/
│   └── calamares/modules/
│       └── locale.conf                   # Calamares の地域・タイムゾーンの既定値（Asia/Tokyo）
└── scripts/
    ├── generate-menus.sh       # GRUB/ISOLINUX メニュー生成（表示名を Motivnavi OS に固定）
    ├── bootstrap-liveroot.sh   # ライブ環境の組み立て（/motivnavi を含めるよう変更済み）
    ├── motivnavi-install.sh    # インストーラー起動ラッパー（sudo -E でパスワードなし起動）
    └── ...
```

## 使い方

1. このフォルダの中身を、ISOを作成するマスター環境の `/etc/penguins-eggs.d/` に配置します。

   ```bash
   sudo cp -r ./* /etc/penguins-eggs.d/
   sudo chmod +x /etc/penguins-eggs.d/scripts/*.sh
   ```

2. 通常どおり eggs でISOを作成します。ISO名には `motivnavi-os-` が付きます。

## ブランディングの変更箇所

| 対象                         | ファイル                                                      | 内容                                           |
| ---------------------------- | ------------------------------------------------------------- | ---------------------------------------------- |
| OS名・URL・配色              | `branding.default/calamares/branding/branding.desc.tmpl`      | 製品名、バージョン、各種リンク、サイドバーの色 |
| スライドショー               | `branding.default/calamares/branding/show.qml`                | 文言・配色・フォント                           |
| ロゴ・バナー                 | `branding.default/calamares/branding/*.png`                   | 画像を差し替え                                 |
| ブートメニュー               | `scripts/generate-menus.sh`、`branding.default/livecd/`       | 表示名・項目名・背景                           |
| インストーラーの起動アイコン | `branding.default/applications/`、`branding.default/artwork/` | 名前・説明・アイコン                           |

バージョン番号（1.0）は、Calamares で必須の `version` と `shortVersion` にのみ記載しています。

## 注意事項

- `componentName: eggs`、アイコン名 `penguins-eggs`、polkit のアクションID など、eggs 本体が参照する内部名は変更しないでください。変更するとインストーラーが起動しなくなります。
- インストーラーは `pkexec` ではなく `scripts/motivnavi-install.sh`（`sudo -E eggs sysinstall calamares`）で起動します。`pkexec` は画面の環境変数を消すため、Calamares が起動できません。
- eggs はルート直下の標準ディレクトリ（bin, sbin, lib, lib64, opt, root, srv, usr, var, etc, boot）しかライブ環境に含めません。`/motivnavi` は `scripts/bootstrap-liveroot.sh` に追加して含めています。
- Calamares はスワップファイルを 512MiB 固定で作り、インストーラで「スワップなし」を選ぶと作りません。`brain.d/base.yaml.tmpl` の `install-swapfile` で、インストール時にスワップファイルを 6GiB で作成（既にあれば作り直し）しています。作った後に空きが 4GiB 未満になる場合と、スワップパーティションを使う場合は何もしません。サイズは `SWAP_TARGET_MIB` で変更できます。
- KDE Wallet はライブ環境・インストール後とも無効にしています（`brain.d/base.yaml.tmpl` の `disable-kwallet` で `/etc/xdg/kwalletrc` を作成し、インストール時にも消しません）。ライブユーザーのウォレットのパスワードは誰も知らず、インストール直後の新規アカウントでも初回ウィザードや、Chromium・Wi-Fi 接続時のパスワード確認ダイアログを出さないためです。`[Wallet][$i]` で固定しているので、ユーザー側の設定では上書きされません。KDE Wallet を使いたい場合は管理者が `/etc/xdg/kwalletrc` を削除・変更してください（アプリによってはパスワードが平文寄りの保存になる場合があります）。
- ログイン画面（SDDM）でもタッチでパスワードを入力できるよう、`brain.d/base.yaml.tmpl` の `sddm-osk` で `/etc/sddm.conf.d/zz-motivnavi-osk.conf` を作成し、グリーターを Wayland（kwin_wayland）で起動して入力メソッドに Fcitx 5 Osk JA の KWin ランチャー（`--sddm`、`/usr/bin` と `/usr/local/bin` の両方を探します）を指定しています。SDDM は `/etc/sddm.conf.d` を名前順・後勝ちで読むため `zz-` で始め、優先される `/etc/sddm.conf` の競合キー（`DisplayServer`・`InputMethod`・`GreeterEnvironment`・`CompositorCommand`）だけを取り除きます。`InputMethod=` と `QT_IM_MODULE=`（空）は Qt 仮想キーボード等がグリーターに入ってキーボードが出なくなるのを防ぐため、`KWIN_IM_SHOW_ALWAYS=1` はタッチ／タブレットモード判定に頼らずパスワード欄のフォーカスで必ず表示するためです。あわせて新規ユーザーの既定の仮想キーボード（`/etc/xdg/kwinrc` の `[Wayland] InputMethod`）も Fcitx 5 Osk JA にしています。この設定はインストール先にもそのまま残ります。
- 画面拡大率は各ユーザーの初回ログイン時だけ決めます（`brain.d/base.yaml.tmpl` の `first-scale-script`／`first-scale-autostart` で `/usr/local/bin/motivnavi-first-scale` と `/etc/xdg/autostart/motivnavi-first-scale.desktop` を作成）。1920x1080 以上の画面は 150%、1280x720 など小さい画面は 100% のままです。判定済みは `~/.config/motivnavi/first-scale-done` で覚えるので、2回目以降のログインでユーザーが変えた拡大率を上書きしません。もう一度判定させたい場合はそのファイルを消してください。
- Chromium の初期設定（日本語UI・検索エンジンGoogle・ブックマーク）は [motivnavi-chromium-settings](https://github.com/jikantoki/motivnavi-chromium-settings) で行います。マスター環境で一度実行しておけば `/etc/chromium` がそのままライブ環境とインストール先に入ります。念のため `brain.d/base.yaml.tmpl` の `install-chromium-defaults` で、インストール時にも `/motivnavi/motivnavi-chromium-settings/chromium-defaults-setup.sh --no-install` を実行しています（無ければ何もしません）。
- Calamares の地域・タイムゾーンの既定値は eggs 標準では Europe/Rome です。`branding/calamares/modules/locale.conf` で Asia/Tokyo に上書きしています（eggs が `eggs sysinstall calamares` の実行時に `installer.d/modules/` へコピーします）。GeoIP による自動判定は使いません。
- `install-system.desktop.tmpl` の `Version=1.0` はデスクトップエントリ仕様のバージョンで、OSのバージョンではありません。
- ブートメニュー（GRUB/ISOLINUX）は日本語表示に対応していないため、英語表記です。
- スライドショーは `Noto Sans CJK JP` フォントを指定しています。未インストールの場合は別の日本語フォントで表示されます。

## クレジット

- インストーラー作成ツール: [penguins-eggs](https://github.com/pieroproietti/penguins-eggs)（Piero Proietti）
- インストーラー: [Calamares](https://calamares.io)

---

Motivnavi OS © 2026 エノキ電気 ENOKI ELECTRONICS
