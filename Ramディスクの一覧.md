**RAMディスク**は、メモリをディスクとして使う。
- 通常のディスクよりも早い。高速なM.2のSSDでは、このメリットは少なそう。SATA（550MB/s）とDDR4の組み合わせのシステムでは、まだ速度にメリットがあるかも。
- 一時キャッシュや常用アプリをメモリに置きSSDの寿命を延ばす。
  - SSD: フラッシュメモリのセルは、書き込みや消去を繰り返すと劣化する。
  - メモリ: 高速かつ、耐久性の問題は無視できる程度。
- 昔、OSが32ビットの時代には、4GBまでのメモリしか利用できなかったので、それ以上搭載して有効活用された。メモリも安く、SSDの安定性も過渡期だったので重宝された。

## 動作条件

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

バグもなく使いやすいので、これでいいと思う。バージョン7.2から日本語翻訳されているが、日本語がやや崩壊している（10か所くらい改善案を送信した:2025年8月）。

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

実際の使用量に応じて、指定サイズ以下ならメモリ使用量を減少させることができる。[日本語訳を提出しておいた](https://sourceforge.net/p/aim-toolkit/tickets/3/)（開発停滞なので本家に内蔵されるかは不明）。手動での **ImDisk Toolkit 日本語化** は、`C:\Program Files\ImDisk\lang.txt` の内容を、提出先の japanese.txt （2個目）で上書きすれば日本語で表示される。メモ帳を右クリックして、管理者として実行して開いて、中身をコピペしないと上書きできないかも。 

/Silent でサインレントインストールできるみたいだが、実際にどう使う？

管理者権限での不具合が出るため、AIM Toolkitに移行したらしい。
* ImDisk ドライバは、Win32 API関数の問題が起こることがあり、一部のアプリは問題を起こす（tmcdosより）。修正されることはない（下記Wikiより）Windows アップデートに失敗することがある。
* Windows 11 24H2以降、ImDiskボリュームからファイルを管理者権限で実行できない。（下記Wikiより）

通常設定では、電源を切るときに内容保存なので、不意に電源が落ちるシステムには向かない。

<!--1GiB書き込み-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 1742 | 3464 |
| SEQ 1M Q1 | 1646 | 2895 |
| RND 4K Q32| 226 | 180 |
| RND 4K Q1 | 156 | 141 |

* [ImDisk Toolkit公式Wiki](https://sourceforge.net/p/imdisk-toolkit/doc/Home/)

### 履歴

* 2025-02-06 : ImDisk Toolkit 更新
* 2025-02-12 : AIM Toolkit 登場
* 2025-03-02 : [ImDisk ドライバの派生改善版](https://github.com/DavidXanatos/ImDisk) Win 11 24H2に互換（AIMよりこれがいいか？）

## AIM Toolkit

実際の使用量に応じて、指定サイズ以下ならメモリ使用量を減少させることができる。日本語訳を提出したので（上記）、いずれ内蔵される。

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

* [SoftPerfect Cache Relocator](https://www.softperfect.com/products/cacherelocator/) ブラウザのキャッシュをRAMディスク上に移動

<!--
* [OSFMount](https://www.osforensics.com/tools/mount-disk-images.html) コマンドライン、ファイルの保存が必要。
* Dataram RAMDisk: 無料版は1GBまで。2016年で停止。
* RamPhantomEX: 2018年に公開終了。友の会32の159:Win10で起動が爆遅
* RAMDA: いろいろサイトが消えてる -->

### SoftPerfect RAM Disk

無料のv3は4GBまでの制限、2016年版なので、ブルースクリーンの不具合が出る可能性もあり。v4は不明だが、無料のv3は指定の時間間隔や、電源を切るときに内容保存なので、不意に電源が落ちるシステムには向かない。

<!--128MiB書き込み?-->
| | Read MB/s | Write MB/s |
| ---- | ---: | ---: |
| SEQ 1M Q8 | 2078 | 2975 |
| SEQ 1M Q1 | 2276 | 3007 |
| RND 4K Q32| 240 | 197 |
| RND 4K Q1 | 266 | 209 |

* バージョン3.4.8（2016年）が無料版の最終バージョン: [freesoft 100](https://freesoft-100.com/review/softperfectramdisk.html), [filehippo](https://filehippo.jp/download_softperfect-ram-disk/3.4.8/) :[Windows 11でも動く](https://nomuinu.net/ramdisk-win11/)

有償版のバージョン4は[マルチスレッド](https://tech-win.jp/2024/06/02/ramdisk%E3%81%AE%E5%AE%9F%E7%94%A8%E7%9A%84%E3%81%AA%E5%88%A9%E7%94%A8%E3%81%A8%E3%83%91%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%B3%E3%82%B9%E6%A4%9C%E8%A8%BC%E9%AB%98%E9%80%9F%E3%81%AA%E3%83%87/)でめっちゃくちゃ高速になる。

