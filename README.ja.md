# AzureArchive 必要リソース

[中文](README.md) | [English](README.en.md) | **日本語** | [한국어](README.ko.md)
> 启动器源码（可公开部分）：<https://github.com/kapa159/aa-launcher>

> 初めての方は [「まずはこれを読んでください」](docs/ja/start-here.md) を先にお読みください。
> 3つのパッケージの区別がつかない場合は、それぞれの説明書をご覧ください。
> 公式サイト： <https://aadoc.foxxlight.top/>

## 一、必要なもの

| 端末 | 本体（必須） | リソースパック（必須） | 合計 |
|---|---|---|---|
| Windows PC | 245.2 MB | 5.66 GB | **5.90 GB** |
| Android スマホ | 326.4 MB | 5.34 GB | **5.66 GB** |
| iPhone / iPad | 171.9 MB | 5.34 GB | **5.51 GB** |

> 全プラットフォームで、インストール用に **15〜20 GB** の空き容量を確保してください。容量よりも読み書き速度が重要です。
> AAECP は任意です — 第2節の末尾を参照してください。

## 二、ダウンロード

**本体と AAECP は単一ファイルです。そのままダウンロードしてください。**
**分割されているのはリソースパック（2 GB 超）だけです。同じ組のパートをすべてダウンロードしてください。**

### Windows PC

- **本体**: 245.2 MB — [ダウンロード](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AzureArchive_Win_1.0.1.zip)
- **リソースパック**: 5.66 GB, 4 分割 — すべて必要
  - [WIN_202412150051.zip.001](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.001) · 1.41 GB
  - [WIN_202412150051.zip.002](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.002) · 1.41 GB
  - [WIN_202412150051.zip.003](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.003) · 1.41 GB
  - [WIN_202412150051.zip.004](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.004) · 1.41 GB

### Android スマホ

- **本体**: 326.4 MB — [ダウンロード](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AzureArchive_AND_0.8.7.apk)
- **リソースパック**: 5.34 GB, 3 分割 — すべて必要
  - [AND_202408202213.zip.001](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AND_202408202213.zip.001) · 1.78 GB
  - [AND_202408202213.zip.002](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AND_202408202213.zip.002) · 1.78 GB
  - [AND_202408202213.zip.003](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AND_202408202213.zip.003) · 1.78 GB

### iPhone / iPad

- **本体**: 171.9 MB — [ダウンロード](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AzureArchive_IOS_0.7.9.2.ipa)
- **リソースパック**: 5.34 GB, 3 分割 — すべて必要
  - [IOS_202408202213.zip.001](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/IOS_202408202213.zip.001) · 1.78 GB
  - [IOS_202408202213.zip.002](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/IOS_202408202213.zip.002) · 1.78 GB
  - [IOS_202408202213.zip.003](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/IOS_202408202213.zip.003) · 1.78 GB

### 任意：AAECP（追加カスタムパック）

単一ファイルで、結合は不要です。AAECP は**手動インストールでは導入できません** — docs フォルダの説明書を参照してください。解凍パスワードは公式サイトにあります。iOS では Android 用のものをそのまま使えます。

- [Extra-WIN-20241023-to-20260818.zip](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/Extra-WIN-20241023-to-20260818.zip) · 761.4 MB
- [Extra-AND-20241023-to-20260818.zip](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/Extra-AND-20241023-to-20260818.zip) · 827.2 MB

### 説明書

4言語で全文を用意しています：

- [まずはこれを読んでください](docs/ja/start-here.md)
- [本体の説明](docs/ja/1-main-app.md)
- [リソースパックの説明](docs/ja/2-resource-pack.md)
- [AAECP の説明](docs/ja/3-aaecp.md)
- [マニフェスト生成ツール（PC）](docs/ja/tool-pc.md)
- [マニフェスト生成ツール（スマホ）](docs/ja/tool-phone.md)

## 三、分割ファイルの結合方法

1. **同じ組のパートをすべて**、**同じフォルダ**にダウンロードする
2. そのフォルダ内の merge-XXX.bat をダブルクリックして完了まで待つ
3. 完全な zip ができます。通常どおり解凍してください

> パートが欠けていたり、別のフォルダに分かれていると結合に失敗します。結合できたらパートファイルは削除して構いません。

## 四、インストール解説

- PC: <https://www.bilibili.com/video/BV17H4y1a7Qo/>
- スマホ: <https://www.bilibili.com/video/BV1nfHaeuEwq/>
- AAECP・PC: <https://www.bilibili.com/video/BV1dBYTzLEc3/>
- AAECP・スマホ: <https://www.bilibili.com/video/BV121sSzwEof/>

## 五、検証（任意・推奨）

回線が不安定な場合は、ダウンロード後に SHA256 を確認することをおすすめします。ファイルが壊れていないか一目で分かります。

    Get-FileHash .文件名.zip -Algorithm SHA256

| ファイル | サイズ | SHA256 |
|---|---|---|
| 不知道怎么办先看这个.txt | 771 B | 0e12c4ab6304803844633f5b7c748a8abca0868b2277aa0198eca94f179554ac |
| AzureArchive_AND_0.8.7.apk | 326.4 MB | 7b63840db8a55618b85249b39b5ede394e2b1b3346e6910a9cdf298e46f81861 |
| AzureArchive_IOS_0.7.9.2.ipa | 171.9 MB | 4f352b24968ab31afa2603070a0963ca028a25cfdde625d244c04d1fba0a00ca |
| AzureArchive_Win_1.0.1.zip | 245.2 MB | e1f2fcc85964e874b8feec8e6bab7076567e41c7fe0e44a0b70948f30b0b6ee1 |
| 下载之前建议优先下载使用说明（本体篇）.txt | 2 KB | 337df4231805715f8fe71c29249de76b53a46c810841477d22da6ae3f02f06e9 |
| AND_202408202213.zip | 5.34 GB | f79cda429732d7d36f6eb7e2082d5ae7133c9d951bbc6f7e0c96e3f21281c80b |
| IOS_202408202213.zip | 5.34 GB | d330920a20262b49bb32f33f517aff43cc9f04544793ad6c6681c377870dadd2 |
| WIN_202412150051.zip | 5.66 GB | 28e39f14a26b90a97af2245b3ae067b85cc1c18da204718060f3bd4fd5c9e330 |
| 下载之前建议优先下载使用说明（资源包篇）.txt | 2 KB | 0a219209824cb2f704e4f55507eecdf5777ae921bcbf40596235935926562221 |
| migrate.ps1 | 891 B | cbb21d16adb0122615a761ff1dfee5db529838220a957f2972b7aad2b8938cba |
| And20241023前-20260818.zip | 827.2 MB | 391e5ad89f44dbfd269a217624801ad333137e5196d579b80441878f356fca20 |
| Win20241023前-20260818.zip | 761.4 MB | d3499609a13b61cacece9500a7c874f65c1459e11eaa726c4e0e72ccf3f23b29 |
| 下载之前建议优先下载使用说明（额外自定义资源包篇）.txt | 875 B | d1a2914d63a59d06ed9a7b88b781a40bebab5a34dc78e9879ee78d9aa3cf7bf4 |
| 手机端使用说明.txt | 2 KB | 300c199f9c47e4a716d8afba2b9c7732bc2d969f54106733f2a929ba5c0ab584 |
| 清单生成器.apk | 4.5 MB | fc9aa09ef24b68479a73131ece17134c094f7b83eac454b28de634e50b4dba20 |
| 生成清单.ps1 | 4 KB | acaecbf19dedf7db50bf0f8000433fcdea603ceb972942e1e70bacd275f60f90 |
| 电脑端使用说明.txt | 2 KB | 41bbfacbe41b26d700445660898ad256671ceccf888cd6ed73fa5d4da4ce1595 |

## 六、補足

- 直リンクでのダウンロードです。登録やログインは不要で、レジュームにも対応しています。
- いったんローカルにダウンロードしてから解凍してください。
- 本体とリソースパックは**必ず対応**しています。別バッチのパックとは組み合わせられません。
- AAECP の解凍パスワードは公式サイトにあります（このページにはありません）。
## 七、免責事項

本プロジェクトは『ブルーアーカイブ』の**非公式**ファンメイドプロジェクトであり、NEXON Korea Corp.、NEXON Games Co., Ltd.、Yostar, Inc.、NAT GAMES Co., Ltd.、上海星嘯網絡科技有限公司とは**一切関係がなく**、認可・提携も受けていません。

**本ページで配布しているリソースパックおよび追加カスタムリソースパックには、『ブルーアーカイブ』のゲーム素材（立ち絵・背景・音声など）が含まれています。これらの著作権および商標権はそれぞれの権利者に帰属し、本プロジェクトはこれらの素材を所有しておらず、いかなる形でも取引・販売していません。** これは AzureArchive という二次創作ツールを正常に動作させるためだけに提供しています。

本ページは**ゲーム本体を配布していません**。内容はすべて無償で、**販売・転売・商用利用は一切禁止**です。本内容を用いた有償サービスの提供も禁止します。利用に伴う結果は利用者自身の責任となります。

権利者からの要請があった場合、該当内容の配布を停止し、削除します。
