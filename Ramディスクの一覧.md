**RAMディスク**は、メモリをディスクとして使う。
- **速度**: 通常のディスクよりも速い。高速なM.2のSSDでは、このメリットは少なそう（3,000MB/秒以上）。HDD向き。従来のSATA（550MB/秒前後）とDDR4の組み合わせのシステムでは、まだ速度にメリットがありそう。
- **延命**: 一時キャッシュや常用アプリをメモリに置きSSDの寿命を延ばす。
  - SSD: フラッシュメモリのセルは、書き込みや消去を繰り返すと劣化する。
  - メモリ: 高速かつ、耐久性の問題は無視できる程度。
- 古い32ビットのOSでは、4GBまでのメモリしか利用できなかったので、それ以上搭載して有効活用された。メモリも安く、SSDの安定性も過渡期だったので重宝された。

## 理論上の速度

理論上の最大までの速度は出ないけど上限がある。M.2 の PCIe 3.0から爆速で読み込むので、どこかの時点で、速度のボトルネックはファイルの読み取り速度ではなく、CPUの処理速度になってくるかと。

| 規格 | 理論上の最大速度 |
| ---- | ---: |
| SATA | 650MB/s |
| PCIe 3.0 | 3,940MB/秒 |
| PCIe 4.0 | 7,880MB/秒 |
| PCIe 5.0 | 15,750MB/秒|

SEQ : 連続した大きなファイル、RND : ランダムに小さなファイルを読み込み実際の使用に近い。Q1は並列処理なし。

PCIe 3.0接続のM.2 SSD
<br>書き込みが遅い
<!--1GiB書き込み-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 3457| 496|
| SEQ 1M Q1 | 2056| 566|
| RND 4K Q32| 293| 174|
| RND 4K Q1 | 37| 93|

メモリ DDR4 2133MHz動作上のImDiskのRAMディスク（同じシステム）<!-- https://www.dell.com/support/manuals/ja-jp/vostro-15-3581-laptop/Vos_3581_Setup_Specifications_Guide/%E3%83%A1%E3%83%A2%E3%83%AA?guid=guid-c35abeb7-b89b-4a6e-b594-c89f23508cd7&lang=ja-jp -->
<!--1GiB書き込み-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 5141| 6692|
| SEQ 1M Q1 | 4778| 5937|
| RND 4K Q32| 593| 500|
| RND 4K Q1 | 323| 276|

## 検証条件

ミニPCの**LIVA Z2**で動作
- メモリ: DDR4 1200 MHz動作のメモリ

### SSD: SATA接続の Sumsung EVO 860
<!--1GiB書き込み-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 562  | 528 |
| SEQ 1M Q1 | 395 | 457 |
| RND 4K Q32| 78 | 70 |
| RND 4K Q1 | 32 | 48 |

### eMMC : LIVA Z2 内蔵ディスク 
SSDというより、かなり高速なHDDという感じか。このドライブは直付けで交換不可なので、バックアップ以外に使わない方針で。
<!--1GiB書き込み-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 277 | 107 |
| SEQ 1M Q1 | 246 | 66 |
| RND 4K Q32| 51 | 30 |
| RND 4K Q1 | 14 | 37 |

## QILING Disk Master

バグもなく使いやすいので、これでいいと思う。バージョン7.2から日本語翻訳されているが、日本語がやや崩壊している（10か所くらい改善案を送信した:2025年8月）。随時保存しているようで、不意に電源が落ちてもデータは残っている。

[更新履歴](https://www.idiskhome.com/main/history.shtml)を見ると、バージョン8からコマンドラインでの作成に対応しているが、方法は不明。（[パーティション操作しか載ってない](https://www.qilingtech.com/article/cmd.shtml)。Win + R で CMD を起動。`cd C:\Program Files\QILING\Disk Master` でインストールフォルダに移動。ここに DiskMasterX は存在しているが）

* [QILING Disk Master](https://forest.watch.impress.co.jp/library/software/dayudiskfree/)

<!--
QILING Disk Master の日本語の翻訳が酷い。
おそらく精度の低い機械翻訳が使われていると思う。

改善案を送る。
「左：現在」「右：修正案」
「創造する」「作成」
「取り去る」「削除」
「閉める」「閉じる」
「に関しては」「情報」
「建てる」「ビルド」
「支える」「サポート」
「形式」「フォーマット」 （注釈：ディスクの初期化のみ。NTFSなどの種類では変更不要）
-->

## ImDisk Toolkit

実際の使用量に応じて、指定サイズ以下ならメモリ使用量を減少させることができる。ただし不安定さが増すっぽい。
通常設定では、電源を切るときに内容保存なので、不意に電源が落ちるシステムには向かない。派生版が出ているのでそれがいいかも。 /Silent でサインレントインストールできるみたいだが、実際にどう使う？

[日本語訳を提出しておいた](https://sourceforge.net/p/aim-toolkit/tickets/3/)（開発中止なので本家に内蔵されるかは不明）。手動での **ImDisk Toolkit 日本語化** は、`C:\Program Files\ImDisk\lang.txt` の内容を、提出先の japanese.txt （2個目）で上書きすれば日本語で表示される。メモ帳を右クリックして、管理者として実行して開いて、中身をコピペしないと上書きできないかも。 

管理者権限での不具合が出るため、AIM Toolkitに移行したらしい。
* ImDisk ドライバは、Win32 API関数の問題が起こることがあり、一部のアプリは問題を起こす（tmcdosより）。修正されることはない（下記Wikiより）Windows アップデートに失敗することがある。
* Windows 11 24H2以降、ImDiskボリュームからファイルを管理者権限で実行できない。（下記Wikiより）

<!--1GiB書き込み-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 1742 | 3464 |
| SEQ 1M Q1 | 1646 | 2895 |
| RND 4K Q32| 226 | 180 |
| RND 4K Q1 | 156 | 141 |

* [ImDisk Toolkit公式Wiki](https://sourceforge.net/p/imdisk-toolkit/doc/Home/)

### 派生の履歴

* 2013-03-09 : [ImDIsk Toolkit](https://sourceforge.net/projects/imdisk-toolkit/) 初版<!--ソースのREADME-->
* 2021-01-25 : [tmcdos/ramdisk](https://github.com/tmcdos/ramdisk) : AIM用のGUI登場 (AIM: Arsenal Image Mounter)  AIMもこの辺で登場か
* 2022-11-16:  [ImDisk ドライバ 本家](https://ltr-data.se/opencode.html#ImDisk)の最終版 (名称 ImDisk Virtual Disk Driver)
* 2025-02-06 : ImDisk Toolkit 更新（最終版ぽい）
* 2025-02-12 : [AIM Toolkit](https://sourceforge.net/projects/imdisk-toolkit/) 登場 (tmcdos/ramdiskが不要になったかと)
* 2025-03-02 : [ImDisk ドライバ 派生版](https://github.com/DavidXanatos/ImDisk) Win 11 24H2に互換（AIMよりこれがいいか？）[Sandboxie](https://github.com/sandboxie-plus/Sandboxie)の開発者がそのソフト内でImDiskを組み込んでいるので、そのまま開発してくれそうだな。

## AIM Toolkit

実際の使用量に応じて、指定サイズ以下ならメモリ使用量を減少させることができる。私が日本語訳を提出し内蔵された。

ImDisk Toolkitの後継で不具合を減らすためにAIMに変更されている（Arsenal Image Mounter）。とのことだが、[マルチスレッドに不向きのためかImDiskより速度が落ちる](https://otogeworks.com/blog/creation-ramdisk-using-aim-toolkit/)とのことで、確かにめちゃ遅くてSSD並み。[AWEをオンにするとシーケンシャルは上がり、ランダムが下がる](https://ysa256.blogspot.com/2025/05/imdisk-toolkitami-toolkit.html)ので、オンにしないほうがいい。

通常設定では、電源を切るときに内容保存なので、不意に電源が落ちるシステムには向かない。
<br>まだ試してないけど、取り外し可能（リムーバブル）に設定すると、すぐに内容をすぐに同期して保存する？

<!--1GiB書き込み-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 655 | 591 |
| SEQ 1M Q1 | 604 | 474 |
| RND 4K Q32| 92 | 83 |
| RND 4K Q1 | 53 | 47 |
<!-- 以前にGUIがなかったので存在するか？ https://github.com/tmcdos/ramdisk -->

## ほかの候補

* [OSFMount](https://www.osforensics.com/tools/mount-disk-images.html) コマンドラインでの指定が必要。ファイルの保存が必要で、[スクリプトがある](https://itest.5ch.net/mevius/test/read.cgi/win/1622384861/17)

開発停止
* RAMDA: [2018年](https://web.archive.org/web/20210616072924/https://www.vector.co.jp/soft/dl/winnt/util/se499939.html)が最終版か。無料は8GBまで。[2024年には消えており](https://qeynos2525.blog.jp/archives/1078534346.html)、開発・サポート停止のよう。
* RamPhantomEX: [2018年に公開終了](https://www.iodata.jp/product/soft/speed/ramphantomex/)。Win10で起動が激遅という情報（RAMディスク友の会32の159）。
* Dataram RAMDisk: (AMD Radeon RAMDiskも同じ): 2016年で停止。無料版は1GBまで。
* BUFFALO RAMDISK: [2013年が最終](https://www.buffalo.jp/support/download/detail/?dl_contents_id=61618)

Windows 10以前
* VSuite Ramdisk: 2010年が最終。過去に既にWin XPが起動できないなどの大きい不具合のため使わなほうがよさげ（freesoft-100参照）。2011年にVSuiteから改名され、現在は有償の[PRIMO](https://www.romexsoftware.com/en-us/primo-ramdisk/changelog.html)。
* Gavotte Ramdisk: 2008年が最終で、32bit用なので、64bitには簡単にインストールできない？機能も単純で、保存機能は備えてない。

### SoftPerfect RAM Disk

無料のv3は4GBまでの制限。2016年版なので、ブルースクリーンの不具合が出る人もいるみたい。v4は不明だが、無料のv3は指定の時間間隔や、電源を切るときに内容を保存なので、不意に電源が落ちるシステムには向かない。

v3.4.8 NTFS
<!--1GiB書き込み-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 3677| 5199|
| SEQ 1M Q1 | 4946| 4908|
| RND 4K Q32| 362 | 346 |
| RND 4K Q1 | 471 | 373 |

v4.4.3 NTFS
<!--1GiB書き込み-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 2043| 3156|
| SEQ 1M Q1 | 1963| 3179|
| RND 4K Q32| 270 | 230 |
| RND 4K Q1 | 253 | 261 |

* バージョン3.4.8（2016年）が無料版の最終バージョン: [freesoft 100](https://freesoft-100.com/review/softperfectramdisk.html) ([アーカイブ](https://web.archive.org/web/20250623090845/https://freesoft-100.com/download/softperfectramdisk/)), [filehippo](https://filehippo.jp/download_softperfect-ram-disk/3.4.8/) :[Windows 11でも動く](https://nomuinu.net/ramdisk-win11/)

有償版のバージョン4は[マルチスレッド](https://tech-win.jp/2024/06/02/ramdisk%E3%81%AE%E5%AE%9F%E7%94%A8%E7%9A%84%E3%81%AA%E5%88%A9%E7%94%A8%E3%81%A8%E3%83%91%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%B3%E3%82%B9%E6%A4%9C%E8%A8%BC%E9%AB%98%E9%80%9F%E3%81%AA%E3%83%87/)でめっちゃくちゃ高速になる。

## 関連ツール

* [SoftPerfect Cache Relocator](https://www.softperfect.com/products/cacherelocator/) : ブラウザのキャッシュをRAMディスク上に移動
* [Prefetch](https://github.com/mhtvsSFrpHdE/prefetch) : 空きメモリに、ソフトウェアとユーザーデータを読み込む。
* [GpuRamDrive](https://github.com/abesada/GpuRamDrive/) : これは派生版なので、オリジナルも更新ないか見る