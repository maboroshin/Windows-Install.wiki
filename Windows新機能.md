**Windows新機能**

* [新バージョン 関連記事](https://pc.watch.impress.co.jp/category/software/windows/newversion/) (PC Watch)
* [Windows 関連記事](https://pc.watch.impress.co.jp/category/software/windows/) (PC Watch)
* [Windows 11 Tips特集](https://ascii.jp/serialarticles/3000969/) (ASCII.jp)
* [Windows 11 Trends](https://atmarkit.itmedia.co.jp/ait/series/26145/index.html) (@IT)
<!--### Windows 12
-->

※覚書: EdgeがないのはWin XP/Vistaまで。Win7/8.1もシェアない。もう切っていいかと。

## Windows 11

* WSH: **Jscript** (Windows操作用のJavaScript)
  * 2025年7月発表、[24H2で、JscriptではなくJScript9Legacyが既定のスクリプトエンジンに](https://forest.watch.impress.co.jp/docs/news/2030817.html)
  * JScript9Legacy: WScript.quit() が使えない？: [WSH JScript Chakra](https://inemaru.hatenablog.com/entry/2018/04/05/055557)(イネマル) / [WSHでChakraエンジンが使えなくなった](https://qiita.com/TETSURO1999/items/37445f87bea043144747)(TETSURO1999)
* WSH: VBScript
  * [2023年に非推奨に。2027年予定で無効化され .vbs が使えなくなり将来削除](https://forest.watch.impress.co.jp/docs/news/1593925.html)
* 音声認識: [2023年12月5日に非推奨に](https://forest.watch.impress.co.jp/docs/news/1552486.html)。代わりは音声アクセスだが、日本語には未対応
  * 音声入力: Windows 11では Win + H で目的である音声入力使えるのでヨシ
* 将来導入予定: [msedit](https://forest.watch.impress.co.jp/docs/serial/yajiuma/2020062.html) DOS用エディタ

### Copilot+ PC
40TOPS以上の性能のNPU（ニューラルプロセッシングユニット）を搭載したCPUでは、Windowsに追加のAI機能がある。2024年6月にMicrosoftが性能基準を発表。
- リコール: 作業履歴を検索
- ペイント:コクリエイター(スケッチから画像生成) / [塗り絵作成](https://pc.watch.impress.co.jp/docs/news/2079861.html)
- ライブキャプションでのリアルタイム翻訳: 日本語から英語への一方向
- Windows Studio エフェクト: 映像や音声エフェクト

ただしSnapdragon Xは、Armアーキテクチャなので一部のソフトウェアが動作しない可能性がある。

### Windows 11 Insider (プレビュー)
- [上タスクバー可能になる/アカウント不要に](https://pc.watch.impress.co.jp/docs/news/2095245.html) (従来からアカウントは設定で可能)
   -[2026年5月から上下左右が可能に](https://pc.watch.impress.co.jp/docs/news/2109715.html)

### Windows 11 25H2

2025年10月？。Win11の最終版ではと噂。2027年10月でサポート終了？
* 新しいウィジェット機能
* より高度なAI統合機能の追加
* 2025年5月: **エクスプローラー高速化** (KB5055627)
* 2025年6月以降: メモ帳: **Markdownに対応**
  * サブスクしていればAIでの文章生成にも対応
* 2025年3月以降: フォント Noto (Win10も/イタリック体もあり)
  * [Chromeが自動設定し戻し方](https://forest.watch.impress.co.jp/docs/serial/yajiuma/2006058.html) / [逆にNotoに揃える](https://pc.watch.impress.co.jp/docs/column/config/2006241.html)
* [パスワード管理ツールの統合](https://pc.watch.impress.co.jp/docs/news/2027182.html)
* ペイント: [Image Creator](https://forest.watch.impress.co.jp/docs/news/1534944.html)(言葉から生成)、[生成消去](https://forest.watch.impress.co.jp/docs/news/1637393.html)(2024年)、[背景の削除](https://forest.watch.impress.co.jp/docs/news/1529778.html)(2023年)
* [エクスプローラーのGit統合オプション](https://forest.watch.impress.co.jp/docs/news/2015419.html)
* [Windows 11初回セットアップ時のOS更新がスキップ可能に](https://pc.watch.impress.co.jp/docs/news/2101893.html)

### Windows 11 24H2

2024年10月 [まとめ](https://pc.watch.impress.co.jp/docs/topic/feature/1628760.html)
* Wi-Fi 7対応: 電波法では2023年12月に許可済み
* **スマホをワイヤレスカメラに**
* 圧縮: **7-Zip圧縮**なども可能に
* Cortana削除、ワードパッド削除
* [ペイント3D非推奨でStoreから削除](https://forest.watch.impress.co.jp/docs/news/1615721.html)
* ターミナル: **sudo** (管理者権限でターミナルを起動しなくても、管理権限で実行)

### Windows 11 23H2

2023年10月 [まとめ](https://pc.watch.impress.co.jp/docs/topic/feature/1544477.html)
* チャットAI: [**Copilot**](https://forest.watch.impress.co.jp/docs/news/1578316.html) (Win10も)
  * WindowsとEdgeに、Edgeでは画像生成も(要ログイン)
* エクスプローラーの新UI ギャラリーなど
* **Windowsバックアップ**: 設定やファイルなどをクラウド同期
* Snipping Tool: **画像から文字列を抽出**可能に
* モニターの**輝度**: コンテンツに基づき調整
* パスキー: 認証情報を保存
* **開発者ホーム**: Visual StudioやGitなどのアプリを簡単にインストール
* **ライブキャプション**: 字幕生成 Win + Ctrl + L ([日本語は2023年7月から](https://pc.watch.impress.co.jp/docs/news/1510378.html))
* [Phone Link: iOSの連携](https://forest.watch.impress.co.jp/docs/news/1496886.html) (旧称 スマホ同期)

### Windows 11 22H2

2022年10月 [まとめ](https://pc.watch.impress.co.jp/docs/topic/feature/1441763.html)
* **Android用Windowsサブシステム**: Amazonストア経由でAndroid用アプリをインストール 日本でも利用可能に
* エクスプローラー: タブ機能を追加
   * **7-zip**, rar, tar, gz の解凍
* タスクバーの改善、ドラッグ＆ドロップ機能の復活
* スナップレイアウトの強化 / 新しいスタートメニューの改良（固定ピンの整理など）
* 近距離共有: Bluetoothオフでも**ネットワーク経由で共有**可能に (ネットワークプロファイルがプライベートで)
* Microsoft Teamsがタスクバーに統合
* **クイックアシスト**: Win11にも搭載

### Windows 11 21H2

2021年10月5日リリース。64ビット版のみ（32ビット版は廃止）
* デザイン言語 Fluent Design
* 中央寄せのスタートメニューと新タスクバー
* [スナップレイアウト](https://pc.watch.impress.co.jp/docs/column/win11tec/1367619.html): シェイクは標準では無効化
* **Wi-Fi 6E** の6GHz対応: 2022年9月以降に日本の電波法で許可される

## Windows 10

2015年7月29日 - 2025年10月14日サポート終了 - 2026年10月13日無償の延長サポート終了
<br>依然として[世界の半分は10](https://pc.watch.impress.co.jp/docs/news/2030227.html)なので、[無償で1年間延長サポート](https://forest.watch.impress.co.jp/docs/serial/yajiuma/2033815.html)となった（[設定](https://forest.watch.impress.co.jp/docs/serial/yajiuma/2033815.html)）
<br>Windows 10 上のEdgeは、[少なくとも2028年10月までサポート](https://forest.watch.impress.co.jp/docs/news/2038428.html)(2025年時点)

### 22H2 (2022 Update)

* Internet Explorer（IE）11 ([2022年6月15日](https://forest.watch.impress.co.jp/docs/news/1325704.html) Win10の**iexplore.exe**はEdgeにリダイレクト)

### 21H2 (November 2021 Update)

### 21H1 (May 2021 Update)
* ブラウザ: 旧 Edge なし

### 2004/20H1 (May 2020 Update)／20H2 (October 2020 Update)

[2003ではなく2004](https://forest.watch.impress.co.jp/docs/news/1220951.html)
* **Windows Subsystem for Linux 2**（**WSL2**）: Linuxを動かす (2004)
* **Wi-Fi 6** と **WPA3** 対応 (2004) : Wi-Fi6のほうが同時接続数が増えても強い/古いWPA2はKRACK攻撃で読み取られる可能性
* ブラウザ: 新 Edge (Chromiumベースに変更)（20H2）

### 1903 (May 2019 Update)／1909 (November 2019 Update)
* ライトテーマ (1903)
* **サンドボックス** (1903)
* Windows Searchの強化 (1909)

### 1809 (October 2018 Update)
* **ダークモード**
* **クリップボード履歴** / クラウドで複数端末でも同期 : Win + V

### 1803 (April 2018 Update)
* タイムライン: 過去30日間に開いたファイルやサイトの履歴
* [近距離共有](https://pc.watch.impress.co.jp/docs/topic/feature/2012680.html) (Wi-FiやBluetoothでファイル共有)
* 集中モード: 通知の管理

### 1709 (Fall Creators Update)
* OneDriveファイルオンデマンド: 必要なときだけダウンロード
* スマートフォン連携: Androidとファイルやり取り、通話
* フォント UDデジタル教科書体

### 1703 (Creators Update)
* ペイント3D (3D描画 2024年に非推奨に)
* 混合現実（Mixed Reality）→ [2023年に中止を発表](https://forest.watch.impress.co.jp/docs/serial/yajiuma/1557715.html)
* ゲームモード
* 夜間モード（ブルーライト軽減）

### 1607 (Anniversary Update)
* クイックアシスト: クイックアシスト同士で接続可能。ほかの端末から操作してもらうリモートアシスタンスの新版
* スケッチ Windows Ink

### 1507 / 1511 (November Update)
* スタートメニュー改善: 従来型 + タイル型
* 新ブラウザ: Edge
* UWP (ユニバーサルWindowsプラットフォーム): 
* 生体認証 Windows Hello
* 仮想デスクトップ
* タスクビュー
* フォント 游ゴシック
* Windows スポットライト: フィードバックを返すとユーザーの好みを学習

## Windows 8

2012年10月26日 - 2023年1月サポート終了 ([Edge 109まで](https://forest.watch.impress.co.jp/docs/news/1462785.html) / FireFox ESR 115まで:機能更新は2023年)
<br>以前のXPの2014年4月のサポート終了から、1年ちょいの2015年7月には、Windows7/8からWindows 10へ無償アップグレードできた。
<br>注意: OneDriveは、[サポート切れOSの同期を終了](https://forest.watch.impress.co.jp/docs/news/1364361.html)していた

* 新しいUI: Metro (フラットデザイン)
* 全画面のスタートメニュー（不評）
* Windowsストア
* 音声AIアシスタント: Cortana (コルタナ, Win8.1)
* **ISOをマウント**
* Internet Explorer 11 (IE11: Win8.1とWin10: 2022年にサポート終了)
  * [KB4567409 (2020年6月) Edgeを自動更新で内臓](https://forest.watch.impress.co.jp/docs/news/1261004.html)
* ☆**USB3.0対応** (高速)

### Windows 7
2009年10月22日 - 2020年1月サポート終了 (Edge 109まで: 上記 KB4567409 / FireFox ESR 115まで)
* フォント Meiryo UI (MS UI Gothic に近い・大部分はメイリオが使用されている)
* VHDをマウント

### Windows Vista

2007年1月30日 - 2017年4月サポート終了 (IE9まで/Firefox ESR 52.9.0 2018年まで)
└ [Supermium](https://github.com/win32ss/supermium) / [r3dfox](https://github.com/Eclipse-Community/r3dfox) が動く
<br>なんか動作がもっさりしてた
* 新しいUI: Aero
* ☆コントロールパネルからの Windows Update
* セキュリティ: ユーザーアカウント制御 (UAC) / BitLocker
* 高速化: SuperFetch / ReadyBoost (共にWin 7からSSDでは無効)
* ☆画面保存: Snipping Tool (Windows キー + Shitft + S)
* メディア書き込み: ☆DVD-R/DVD-RW/DVD-R DL, DVD+R/DVD+RW/DVD+R DL, SP2からBD-R/BD-RE 各DLも対応 (Blu-ray:BD再生にはWin11でも要アプリ)

## Windows XP

[2001年10月25日リリース](https://pc.watch.impress.co.jp/docs/article/20011025/xp2.htm) - [2014年4月9日サポート終了](https://pc.watch.impress.co.jp/docs/news/643545.html) (IE8まで/Firefox ESR 52.9.0 2018年まで)
* 新しいUI: Luna
* ☆**ClearType**フォントで、液晶画面での視認性向上
  * ☆フォント **メイリオ** 2008年 (Vistaに標準搭載)
* **PowerShell** (2003年)
* ウイルス対策: **Windows Defender** (2005年) これ以降、Windowsにウイルス対策ソフト入り
* **リモートアシスタンス**: ほかの端末から操作してもらう
* リモートデスクトップ (Pro版のみ): Terminal Service経由でログイン（RDP Wrapperで同時1人の制限を解除/Server版で複数ユーザー同時ログイン）
* 64bit版 (2005年) : 32bit版では、メモリの上限が4GBまでだった (2010年前後:メモリが安く使えない領域をRAMディスクにし使った)
* ファイルシステム: GPTのパーティション方式の普及で、従来のMBRのドライブの上限2TBを超えた（2010年前後）
* USB 2.0対応
* メディア書き込み: CD-R/CD-RW/DVD-RAMに標準対応

### Windows Me

1990年代後半に、一部の層にパソコンでのネットが普及し始めた。昔は、23時-8時に低速でネットし放題というテレホーダイがあった。高速で無制限のイッツコムのケーブルネットが1998年。中間のADSLが1999年。最高速の一般家庭の光ファイバーが2001年。NapsterやWinnyなどファイル共有が登場。

* 32bit Windows 2000 (2000年2月) -> 次のWindows XP : 32bit のNT系も並行してたが主流ではなかった。システムが落ちにくい安定している。
  * ファイルシステム: NTFSでより破損しにくく堅牢に
* 32bitだが16bitを含む: Windows 95 -> Windows 98 -> Windows Me (**2000年9月**)
  * ファイルシステム: FAT32で1ファイル4GBまで
  * ☆**WSH** (Windows Scripting Host) : JScript (WindowsのJavaScript) とVBscriptによる、より高度なバッチファイル (JavaScriptかVB構文でWindowsの機能にアクセスできる) JavaScriptは、EcmaScript (ES) のES3程度と古いため最近の記法は使えない
  * リモートデスクトップ NetMeeting経由で画面共有

それ以前の、16bit: Windows 2.0 から Windows 3.1 / 1984年の Apple Macintosh が初の大衆向けにGUIのあるパーソナルコンピュータ
