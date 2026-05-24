**Windowsのインストール**では、面倒な作業がたくさんある。**Windows 10**から、デジタル認証でプロダクトキーの入力は不要になり、アップデートも超簡単になったが、以下をなるべく簡略化したい。

- インストール工程のクリック作業 → 自動化
- ドライバーのインストール → 統合や、サイレントインストール
- アップデートのインストール → 統合（そんなに手間ではないが）
- ソフトウェアのインストール → ポータブル化（主にポータブルアプリで探す）
- Windows設定 / Edge設定

## インストール前

* [Windows バックアップ: インストール時に設定を復元できる](https://pc.watch.impress.co.jp/docs/topic/feature/1651862.html)
  * [移行されないデータ](https://pc.watch.impress.co.jp/docs/topic/feature/1472193.html#c05): Win10から復元するには、IMEの辞書、壁紙、ピン留め、インストールアプリ、音楽・動画などはこの機能でバックアップされてない
* BIOS/UEFIでAHCIがオンかを確認。オンで読み書きが高速化。たいてい大丈夫だろうが、2019年発売のDELLのノートPCでは初期値がオフのものがあった。
* Windowsのパーティション設定の画面で、ここのバッチファイルを使い、末端に回復パーティションを置く推奨された方法をとる（ディスクを初期化フォーマットするので注意: 先に使用法を理解しよう）：[Windows 11/10を最適なパーティション構成でクリーンインストール](https://solomon-review.net/windows10-create-best-partition-layout/)

## インストール

USBブートしISOファイルを使いインストール<br>
[Ventoy](https://www.ventoy.net/en/download.html) でUSBメモリをフォーマットし、好きなISOファイルを入れておく。複数のISOから選択してインストールできる。
* ISO [Windows 11](https://www.microsoft.com/software-download/windows11) / [Windows 10](https://www.microsoft.com/software-download/windows10) ([リリースノート](https://learn.microsoft.com/windows/release-health/))

[Ventoyの起動方法: 「OSをライブで起動」の1と2で説明](https://github.com/maboroshin/translation/wiki/Linux-%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E7%BF%BB%E8%A8%B3#os%E3%82%92%E3%83%A9%E3%82%A4%E3%83%96%E3%81%A7%E8%B5%B7%E5%8B%95)
* VentoyではISOを選択する以外に、F4: Windowsを起動、F5: 電源からUEFIを起動できる
* Win 11 未対応のPCにインストールする設定: F5 の Temporary Control Settings (制御用の設定: この私の翻訳でVentoyに提出済みではある)
  * Bypass CPU/TPM/SecureBoot check when install Windows 11 (Windows 11インストール時にCPU/TPM/セキュアブートの検査を省略)
    * リスクはある → [Windows 11を無理やりインストールして大丈夫？](https://forest.watch.impress.co.jp/docs/serial/yajiuma/1659484.html)
  * Bypass online account requirement when install Windows 11 (Windows 11インストールに必要なオンラインアカウント要求を省略)
    * 参考: [俺はローカルアカウントで使いたいんだよ！](https://pc.watch.impress.co.jp/docs/topic/feature/2036750.html)

## バックアップ
バックアップと復元アプリでインストール直後の状態を保存。ドライバーのインストール直後など好きなタイミングでバックアップ！<br>
[Macrium Reflect Free Edition v8.0.7783 64bit](https://download.macrium.com/reflect/v8/v8.0.7783/reflect_setup_free_x64.exe) ([32bit](https://download.macrium.com/reflect/v8/v8.0.7783/reflect_setup_free_x86.exe)) この2023年12月版でこのソフトの無料版が終了しているのでこれを使用（v8.1以降は有料化）
* v7までは[正確な日本語化ファイルがある](https://nakapon.hatenablog.com/entry/2021/11/19/120423)。けど、Win11用にはv8がいい。2021年にWin11が出た直後の[v7.3.6391](https://download.macrium.com/reflect/v7/v7.3.6391/reflect_home_setup_x64.exe)なので、v8以降の2年間のバグ修正がある。

## ドライバー
- システムやマザーボードのドライバ（自分で検索）
  - チップセット INF ユーティリティー
しかし以下はよく搭載されている
- [インテル® ドライバー & サポート・アシスタント](https://www.intel.co.jp/content/www/jp/ja/support/detect.html) (メインPCのみでいい)
- [Intel グラフィックスドライバー一覧](https://www.intel.co.jp/content/www/jp/ja/support/articles/000090440/graphics.html)
  - [Intel 第7世代から第10世代 グラフィックス ドライバー](https://www.intel.co.jp/content/www/jp/ja/download/776137/intel-7th-10th-gen-processor-graphics-windows.html)
- [Intel Wi-Fi ドライバー](https://www.intel.co.jp/content/www/jp/ja/download/19351/intel-wireless-wi-fi-drivers-for-windows-10-and-windows-11.html)
- [Intel Bluetooth ドライバー](https://www.intel.co.jp/content/www/jp/ja/download/18649/intel-wireless-bluetooth-drivers-for-windows-10-and-windows-11.html)
- [Realtek PCIe Ethernet](https://www.realtek.com/Download/List?cate_id=584)
- ~~[Realtek High Definition Audio](https://www.realtek.com/Download/List?cate_id=593)~~ これは標準ドライバーのままにしようかと
- [Eizo Screen InStyle](https://www.eizo.co.jp/support/db/products/software/search?k=InStyle) (Eizo モニタのみ)

### フォルダー構成

→ [こちらからダウンロード](https://github.com/maboroshin/Windows-Install): 各種インストーラーを配置し、各バッチファイルを実行すればサイレントインストールを実行します。すべて終わったらWindowsを再起動します。

フォルダ構成は以下で想定。ファイル名は例で、バージョン番号は自動補完される。構文を簡単にするためフォルダ名は空白なしで作成。
<br>☆: 手動で実行するファイル
* _Install_Chipset.js : 一番最初に実行すべき。古いドライバではなく、ドライバ自体がなく不明なデバイスになってることがあるので。
* Install_0_Network.bat : 先にネットワークにつなげたい。
* Install_GPU_intel.bat : 表示に問題がなければ、ほかのドライバーのインストールがひと段落してからでもいい。
* Install_Assistant.bat : 最新ドライバーの更新を検出するのが目的。同じドライバを使うPCのうち1台に入っていれば検出できる。
* Install_Eizo.bat : Eizoのモニターを使っている場合のみ。Screen InStyleというソフト。

~~~
Driver\
├─ ☆ Install_0_Network.bat
├─ ☆ Install_Assistant.bat
├─ ☆ Install_Eizo.bat
├─ ☆ Install_GPU_intel.bat
├─ .ventoyignore
├── System_AnySystemName\
│   └── ☆ _Install_Chipset.js
│   └── Intel-chipset_10.1.00001.0001\
│       └── SetupChipset.exe
├── New\
│   ├─ gfx_win_101.2135.exe
│   ├─ Intel-Driver-and-Support-Assistant-Installer.exe
│   ├─ BT-23.150.0-64UWD-Win10-Win11.exe
│   ├─ WiFi-23.150.0-Driver64-Win10-Win11.exe
│   └── RealtekGBE\
│       └── Install_Win11_Win10_10076_06242025.exe
└── Eizo\
    └── SIS1117_Setup.exe
~~~

### Script フォルダ

* _del.js : 不要なファイルとフォルダを削除。delList.txtの各行が削除対象。
* _lnk.js : リンクを作成。送る (SendTo) に GetFullPath.js を登録。
* delList.txt
* GetFullPath.js : ドロップしたファイルのフルパスをコピーする。delList.txt への登録を補助。

インストール後にドライブをバックアップ

## ソフトウェア

- ポータブル版や、[PortableApps.com](https://portableapps.com/ja)（私が翻訳をかなり改善） を使い別のドライブに置いておけばインストールする必要がない。

Microsoft Storeアプリからインストールすると自動更新してくれる
- 輝度調整 Twinkle Tray ([Microsoft Store](https://apps.microsoft.com/detail/9PLJWWSV01LK)) (対応モニタのみ)
- 音量調整 EarTrumpet ([Microsoft Store](https://apps.microsoft.com/detail/9NBLGGH516XP))
- Auto Dark Mode ([Microsoft Store](https://apps.microsoft.com/detail/XP8JK4HZBVF435)) 7-18時以降ダークモードに（以上3アプリは私が日本語化）
- [ExplorerPatcher](https://github.com/valinet/ExplorerPatcher/releases) (Win11で上部タスクバーを実現: リンク先の注意は必読)
- [iTunes](https://www.apple.com/jp/itunes/) ([Microsoft Store](https://apps.microsoft.com/detail/9PB2MZ1ZMB1S)) または7-Zipなどで分解し、それぞれをサイレントインストール
- ほか要インストールのアプリ、各種の開発環境を含む
- [UniGetUI](https://github.com/valinet/ExplorerPatcher/releases) ([Microsoft Store](https://apps.microsoft.com/detail/XPFFTQ032PTPHF)) (インストールアプリの管理＆バンドルとして組み合わせを保存できる)

非 Microsoft Store のソフトウェア
- [RAMディスク作成](https://github.com/maboroshin/Windows-Install/wiki/Ram%E3%83%87%E3%82%A3%E3%82%B9%E3%82%AF%E3%81%AE%E4%B8%80%E8%A6%A7) Imdiskの派生版か、QILING

### Wingetでインストール
ターミナル Powershell (管理者) で以下をコピペし実行（IDぽい文字列のが、Storeからのダウンロード）

初回に、文字化けして Y と Ｎ が出るので、Ｙesを選択。

Twinkle Tray
```
winget install 9PLJWWSV01LK

```
EarTrumpet + Auto Dark Mode
```
winget install 9NBLGGH516XP
winget install XP8JK4HZBVF435
```
ExplorerPatcher
```
winget install ExplorerPatcher
```

インストール後にドライブをバックアップ

## 設定

[最適化](最適化) : こちらのページで調査中  

### 視覚効果

- スタート 右クリック（設定） - システム - バージョン情報（Win10では不要） - システムの詳細設定 - パフォーマンス 設定 - 視覚効果

Win11/Win10<!--文字列 https://atmarkit.itmedia.co.jp/ait/articles/2404/01/news009.html -->
- **アイ**コンの代わりに縮小版を表示する
- **スク**リーンフォントの緑を滑らかにする
- **タス**クバーの**縮**小版のプレビューを保存する
- **デス**クトップのアイコン名に影を付ける
- **ドラ**ッグ中のウィンドウの内容を表示する
- **マウ**スポインタの下に影を表示する

半透明の選択ツールはオフにしてもWindows 10では反映しない？

XPでは ウィ スク デス ドラ マウ だけオンにしてたけど。少し内容が変わった。
<br>Win10/Win11 は アイ スク タス縮 デス ドラ マウ。
<br>XP用
- **ウィ**ンドウとボタンに視覚スタイルを使用
- **スク**リーンフォントの緑を滑らかにする
- **デス**クトップのアイコン名に影を付ける
- **ドラ**ッグ中のウィンドウの内容を表示する
- **マウ**スポインタの下に影を表示する

<!--
仮想メモリ

- 視覚効果 の横の 詳細設定

環境変数
-->

### ほか

- スタート 設定 アプリ スタートアップ OneDrive (Win 10ではトレイアイコン右クリック 設定)
- 設定 - 電源とスリープ - 画面 2時間 / スリープ なし (LIVA Z2)
- - 細かく設定
- 設定 - Bluetooth オフ (未使用の場合)
- 設定 - サウンド - サウンドデバイスを管理 - 入力デバイス 無効
- 設定 - 通知とアクション - オフ 不要な通知
- 設定 - その他のマウスオプション - ポインターの速度 右へ1個移動（右に4個空白）
- スタートメニュー
  - 初期状態の不要なピン留め外す : Outlook LinkedIn XBOX ソリティアなど
  - ピン留め追加 : メモ帳 ペイントなど
  - スタートアップに登録するには Win + R で shell:startup のフォルダにショートカット登録
- タスクバー 色々と消す / 不要なトレイアイコンはドラッグして非表示の中へ移動
  - Outlook Store / 検索 アイコンのみ / タスクビューとウィジット オフ
- 壁紙
- マウスポインタ
- デスクトップ Edgeのショートカット削除 / アイコン非表示
<!--自動起動したい - スタートにアプリ登録 (MauSuji)-->

* [パーツ高騰時代 メモリ節約術](https://pc.watch.impress.co.jp/docs/topic/feature/2086014.html)

### 電源オプション

- 電源ボタンの動作を選択する - 現在利用可能ではない設定を変更 - 高速スタートアップ オフ
  - 一部PC：スリープ オフにし 休止状態 オン（先に、管理者で実行のコマンドラインで powercfg /hibernate on ）

設定後にドライブをバックアップ

### 音声入力

* マイク: 設定 - システム - サウンド - 入力 マイク

* Windows [音声認識](https://support.microsoft.com/windows/83ff75bd-63eb-0b6c-18d4-6fae94050571) ([2023年12月5日に非推奨を発表し、音声アクセスを案内](https://forest.watch.impress.co.jp/docs/news/1552486.html))
  * Windows キー + Ctrl + S (Win 10では 音声認識をセットアップ)
  * [音声認識コマンドの一覧](https://go.microsoft.com/fwlink/?LinkId=243077)
  * Win 10: スタート - Windows 簡単操作 - 音声認識 (Win10では精度が低く、対象アプリも少ない)
  * 音声認識を停止「聞き取りを停止」
  * 音声認識を再開「聞き取りを開始」/または手動では、マイクボタン または Win + Ctrl
* Windows [音声アクセス](https://support.microsoft.com/topic/4dcd23ee-f1b9-4fd1-bacc-862ab611f55d) (Windows 11 22H2 以降: しかしまだ日本語未対応)

* [音声入力](https://support.microsoft.com/windows/fec94565-c4bd-329d-e59a-af033fa5689f) (Windows 11)
  * Win + H
  * Win 10ではエラー: 現在の言語ではディクテーションを使用できません (Win 10では、日本語は対象言語ではない: 上記リンク参照)

AIに聞こう: `WindowsでGoogle音声入力を、Googleドキュメント以外で使うには`

## Edge 設定

Edge を起動し初期設定

- 設定 「検索エンジン」と検索 - Googleに変更
- プロファイル Microsoft Rewards オフ
- 検索と接続されたエクスペリエンス Microsoft Edge のショッピング オフ

拡張機能
- 広告を消す [uBlock Origin](https://ublockorigin.com/jp)
- 夜にダークモードに [Dark Reader](https://darkreader.org/) （私が翻訳）

お気に入りに、よく使うもの登録（FireFoxなどドラッグ＆ドロップでも可能）
- [Wayback Machine](https://web.archive.org/)
- [ChatGPT](https://chatgpt.com/ja-JP/)
- [Perplexity](https://perplexity.ai/)
- [DeepL](https://www.deepl.com/translator)
- [AlternativeTo](https://alternativeto.net/)

設定後にドライブをバックアップ

## Windows XP 時代のメモ

&nbsp;&nbsp;→ 「[Windows新機能](Windows新機能)」も参照

**Windows XP**では、プロダクトキーの入力、サービスパックのインストールなど、より面倒だったので以下のアプリで統合していた。

- [hfslip まとめ](https://w.atwiki.jp/hfslip/)
- [nLite](https://www.nliteos.com/nlite.html)

Windows XP は2014年4月にサポート終了し、Windows 8.1を使ってたけど、すぐ2015年7月の Windows 10 のリリースで無償アップグレードが開始された。以降は、バックアップに戻すことが多く、インストール方法は色々と忘れている。さらに Windows 11 へと無償アップグレードできる。しかしハードウェアの要件が厳しく、中身のマザーボードを入れ替えてないと難しいだろう。しかしまた、要件を回避し強制的にWindows 11にすることもできる。それでも2018年以降のPCで、メモリの増加と、HDDならSSDへと強化は必要だろう。

| OS | 発売日 | 延長サポート終了日 | 年数 |
| ---- | ---- | ---- | ---: |
| Windows XP | 2001年10月25日 | 2014年4月 | 12.5年 |
| Windows Vista | 2007年1月30日 | 2017年4月 | 10年 |
| Windows 7 | 2009年10月22日 | 2020年1月 | 10年 |
| Windows 8/8.1 | 2012年10月26日 | 2023年1月 | 10年 |
| Windows 10 | 2015年7月29日 | 2025年10月14日 | 10年 |
| Windows 10 | [無償で1年間延長](https://forest.watch.impress.co.jp/docs/serial/yajiuma/2033815.html) [設定](https://forest.watch.impress.co.jp/docs/serial/yajiuma/2033815.html) | 2026年10月13日 | 11年 |
| Windows 11 | 2021年10月5日 | |

※ Windows 10 上のEdgeは、少なくとも2028年10月までサポート