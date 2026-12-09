# AzureArchive 필수 리소스

[中文](README.md) | [English](README.en.md) | [日本語](README.ja.md) | **한국어**
> 启动器源码（可公开部分）：<https://github.com/kapa159/aa-launcher>

> 처음이신가요? [「먼저 이것부터 읽어 주세요」](docs/ko/start-here.md) 를 먼저 읽어 주세요.
> 세 패키지가 헷갈린다면, 각 폴더의 설명서를 참고하세요.
> 공식 사이트: <https://aadoc.foxxlight.top/>

## 1. 필요한 것

| 기기 | 본체(필수) | 리소스 팩(필수) | 합계 |
|---|---|---|---|
| Windows PC | 245.2 MB | 5.66 GB | **5.90 GB** |
| Android 휴대폰 | 326.4 MB | 5.34 GB | **5.66 GB** |
| iPhone / iPad | 171.9 MB | 5.34 GB | **5.51 GB** |

> 모든 플랫폼에서 설치를 위해 **15~20 GB** 여유 공간을 확보하세요. 용량보다 읽기·쓰기 속도가 더 중요합니다.
> AAECP는 선택 사항입니다 — 2절 끝부분을 참고하세요.

## 2. 다운로드

**본체와 AAECP는 단일 파일입니다. 그대로 내려받으세요.**
**분할된 것은 리소스 팩(2 GB 초과)뿐입니다. 같은 묶음의 조각을 모두 받아 주세요.**

### Windows PC

- **본체**: 245.2 MB — [다운로드](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AzureArchive_Win_1.0.1.zip)
- **리소스 팩**: 5.66 GB, 4 개 조각 — 전부 필요
  - [WIN_202412150051.zip.001](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.001) · 1.41 GB
  - [WIN_202412150051.zip.002](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.002) · 1.41 GB
  - [WIN_202412150051.zip.003](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.003) · 1.41 GB
  - [WIN_202412150051.zip.004](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/WIN_202412150051.zip.004) · 1.41 GB

### Android 휴대폰

- **본체**: 326.4 MB — [다운로드](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AzureArchive_AND_0.8.7.apk)
- **리소스 팩**: 5.34 GB, 3 개 조각 — 전부 필요
  - [AND_202408202213.zip.001](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AND_202408202213.zip.001) · 1.78 GB
  - [AND_202408202213.zip.002](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AND_202408202213.zip.002) · 1.78 GB
  - [AND_202408202213.zip.003](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AND_202408202213.zip.003) · 1.78 GB

### iPhone / iPad

- **본체**: 171.9 MB — [다운로드](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/AzureArchive_IOS_0.7.9.2.ipa)
- **리소스 팩**: 5.34 GB, 3 개 조각 — 전부 필요
  - [IOS_202408202213.zip.001](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/IOS_202408202213.zip.001) · 1.78 GB
  - [IOS_202408202213.zip.002](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/IOS_202408202213.zip.002) · 1.78 GB
  - [IOS_202408202213.zip.003](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/IOS_202408202213.zip.003) · 1.78 GB

### 선택: AAECP(추가 커스텀 팩)

단일 파일이며 합칠 필요가 없습니다. AAECP는 **수동 설치 방식으로 설치할 수 없습니다** — docs 폴더의 설명서를 참고하세요. 압축 해제 비밀번호는 공식 사이트에 있습니다. iOS에서는 Android용을 그대로 쓸 수 있습니다.

- [Extra-WIN-20241023-to-20260818.zip](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/Extra-WIN-20241023-to-20260818.zip) · 761.4 MB
- [Extra-AND-20241023-to-20260818.zip](https://github.com/kapa159/AzureArchive-dist/releases/download/v1.0.0/Extra-AND-20241023-to-20260818.zip) · 827.2 MB

### 설명서

4개 언어로 전문을 제공합니다:

- [먼저 이것부터 읽어 주세요](docs/ko/start-here.md)
- [본체 안내](docs/ko/1-main-app.md)
- [리소스 팩 안내](docs/ko/2-resource-pack.md)
- [AAECP 안내](docs/ko/3-aaecp.md)
- [매니페스트 생성기(PC)](docs/ko/tool-pc.md)
- [매니페스트 생성기(휴대폰)](docs/ko/tool-phone.md)

## 3. 분할 파일 합치는 방법

1. **같은 묶음의 조각을 전부** **같은 폴더**에 내려받기
2. 그 폴더의 merge-XXX.bat을 더블클릭하고 끝날 때까지 기다리기
3. 완전한 zip이 생성됩니다. 평소처럼 압축을 푸세요

> 조각이 빠졌거나 서로 다른 폴더에 있으면 합치기가 실패합니다. 합친 뒤에는 조각 파일을 지워도 됩니다.

## 4. 설치 영상

- PC: <https://www.bilibili.com/video/BV17H4y1a7Qo/>
- 휴대폰: <https://www.bilibili.com/video/BV1nfHaeuEwq/>
- AAECP · PC: <https://www.bilibili.com/video/BV1dBYTzLEc3/>
- AAECP · 휴대폰: <https://www.bilibili.com/video/BV121sSzwEof/>

## 5. 검증(선택, 권장)

회선이 불안정하다면 다운로드 후 SHA256을 확인하는 것을 권장합니다. 파일이 손상됐는지 바로 알 수 있습니다.

    Get-FileHash .文件名.zip -Algorithm SHA256

| 파일 | 크기 | SHA256 |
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

## 6. 참고

- 직접 링크 다운로드입니다. 가입이나 로그인이 필요 없고 이어받기를 지원합니다.
- 먼저 로컬에 내려받은 뒤 압축을 풀어 주세요.
- 본체와 리소스 팩은 **반드시 서로 맞습니다.** 다른 배치의 팩과는 조합할 수 없습니다.
- AAECP 압축 해제 비밀번호는 공식 사이트에 있습니다(이 페이지에는 없습니다).
## 7. 면책 조항

이 프로젝트는 《블루 아카이브》의 **비공식** 팬메이드 프로젝트이며, NEXON Korea Corp., NEXON Games Co., Ltd., Yostar, Inc., NAT GAMES Co., Ltd., 상하이 싱샤오 네트워크 테크놀로지와 **아무런 제휴·후원·연결 관계가 없습니다**.

**이 페이지에서 배포하는 리소스 팩과 추가 커스텀 리소스 팩에는 《블루 아카이브》의 게임 애셋(일러스트, 배경, 오디오 등)이 포함되어 있습니다. 해당 애셋의 저작권과 상표권은 각 권리자에게 있으며, 본 프로젝트는 해당 애셋을 소유하지 않고 어떤 형태로도 거래·판매하지 않습니다.** 이는 AzureArchive 2차 창작 도구가 정상적으로 동작하기 위해서만 제공됩니다.

이 페이지는 **게임 본체를 배포하지 않습니다**. 모든 내용은 무료이며 **판매·재판매·상업적 이용은 금지**됩니다. 본 내용을 이용한 유료 서비스 제공도 금지합니다. 사용에 따른 모든 결과는 사용자 본인의 책임입니다.

권리자가 요청할 경우 해당 내용의 배포를 중단하고 삭제합니다.
