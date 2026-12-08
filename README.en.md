# AzureArchive Essential Resources

[中文](README.md) | **English** | [日本語](README.ja.md) | [한국어](README.ko.md)

> New here? Read the [Start Here guide](docs/en/start-here.md) first.
> Cannot tell the three packages apart? Each one has its own guide below.
> Official site: <https://aadoc.foxxlight.top/>

## 1. What you need

| Your device | Main App (required) | Resource Pack (required) | Total |
|---|---|---|---|
| Windows PC | 245.2 MB | 5.66 GB | **5.90 GB** |
| Android phone | 326.4 MB | 5.34 GB | **5.66 GB** |
| iPhone / iPad | 171.9 MB | 5.34 GB | **5.51 GB** |

> All three platforms should have **15–20 GB** of free space for the install; storage speed matters more than capacity.
> The AAECP is optional — see the end of section 2.

## 2. Download

**The Main App and the AAECP are single files — just download them.**
**Only the Resource Packs (over 2 GB) are split into parts. Download every part of the same pack.**

### Windows PC

- **Main App**: 245.2 MB — [Download](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AzureArchive_Win_1.0.1.zip)
- **Resource Pack**: 5.66 GB, 4 parts — all required
  - [WIN_202412150051.zip.001](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.001) · 1.41 GB
  - [WIN_202412150051.zip.002](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.002) · 1.41 GB
  - [WIN_202412150051.zip.003](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.003) · 1.41 GB
  - [WIN_202412150051.zip.004](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.004) · 1.41 GB

### Android phone

- **Main App**: 326.4 MB — [Download](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AzureArchive_AND_0.8.7.apk)
- **Resource Pack**: 5.34 GB, 3 parts — all required
  - [AND_202408202213.zip.001](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AND_202408202213.zip.001) · 1.78 GB
  - [AND_202408202213.zip.002](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AND_202408202213.zip.002) · 1.78 GB
  - [AND_202408202213.zip.003](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AND_202408202213.zip.003) · 1.78 GB

### iPhone / iPad

- **Main App**: 171.9 MB — [Download](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AzureArchive_IOS_0.7.9.2.ipa)
- **Resource Pack**: 5.34 GB, 3 parts — all required
  - [IOS_202408202213.zip.001](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/IOS_202408202213.zip.001) · 1.78 GB
  - [IOS_202408202213.zip.002](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/IOS_202408202213.zip.002) · 1.78 GB
  - [IOS_202408202213.zip.003](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/IOS_202408202213.zip.003) · 1.78 GB

### Optional: AAECP (Extra Custom Pack)

Single files, no merging needed. An AAECP **cannot** be installed the manual way — see its guide in the docs folder. The extraction password is on the official site. iOS can use the Android AAECP.

- [Extra-WIN-20241023-to-20260818.zip](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/Extra-WIN-20241023-to-20260818.zip) · 761.4 MB
- [Extra-AND-20241023-to-20260818.zip](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/Extra-AND-20241023-to-20260818.zip) · 827.2 MB

### Documentation

Full guides, available in four languages:

- [Start Here](docs/en/start-here.md)
- [Main App guide](docs/en/1-main-app.md)
- [Resource Pack guide](docs/en/2-resource-pack.md)
- [AAECP guide](docs/en/3-aaecp.md)
- [Manifest Generator (PC)](docs/en/tool-pc.md)
- [Manifest Generator (phone)](docs/en/tool-phone.md)

## 3. Merging split archives

1. Download **all parts of one pack** into the **same folder**
2. Double-click the merge-XXX.bat in that folder and wait for it to finish
3. You get the complete zip — extract it normally

> A missing part, or parts spread across different folders, will break the merge. Once merged successfully you can delete the part files.

## 4. Installation videos

- PC: <https://www.bilibili.com/video/BV17H4y1a7Qo/>
- Phone: <https://www.bilibili.com/video/BV1nfHaeuEwq/>
- AAECP · PC: <https://www.bilibili.com/video/BV1dBYTzLEc3/>
- AAECP · Phone: <https://www.bilibili.com/video/BV121sSzwEof/>

## 5. Verify (optional, recommended)

If your connection is unstable, check the SHA256 after downloading — it tells you immediately whether the file is damaged.

    Get-FileHash .文件名.zip -Algorithm SHA256

| File | Size | SHA256 |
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

## 6. Notes

- Direct download — no account or login required, and it supports resuming.
- Download the file locally, then extract it.
- The Main App and the Resource Pack **must match**. Packs from a different batch will not work with this client.
- The AAECP extraction password is on the official site, not on this page.
## 7. Disclaimer

This is an **unofficial** fan project for Blue Archive. It is **not affiliated with, endorsed by, or connected to** NEXON Korea Corp., NEXON Games Co., Ltd., Yostar, Inc., NAT GAMES Co., Ltd., or Shanghai Xingxiao Network Technology Co., Ltd.

**The resource packs and extra custom resource packs distributed on this page contain game assets from Blue Archive (character sprites, backgrounds, audio, and so on). Those assets remain the property and copyright of their respective rights holders; **this project does not own them and does not trade or sell them in any way**.** They are packaged from the game client for offline use and are provided solely so that the AzureArchive fan tool can run properly.

This page does **not** distribute the game client itself. Everything here is free of charge; **selling, reselling, or any commercial use is prohibited**, as is offering paid services based on this content. Users are responsible for complying with local laws and for any consequences arising from use of these files.

If a rights holder requests it, distribution of the affected content will stop and the files will be removed.
