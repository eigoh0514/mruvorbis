# mruvorbis.dll

Ogg Vorbis（`.ogg`）のサウンドを再生・書き出す Windows 用の DLL です。C の関数（`extern "C"`）で呼び出せるので、C / C++ のほか、DLL を読み込める言語から使えます。
ALC Software Laboratory（ALCSoftLab）が無料で配布しています。

- 今の版: **1.4.0.0**（2026-12-20）
- ダウンロード: このリポジトリの [Releases](../../releases)
- 変更の履歴: [CHANGELOG.md](CHANGELOG.md)
- サイト: https://alcsoftlab.com/tools/mruvorbis

> このリポジトリには、説明の文書だけを置いています。DLL・見本は Releases の zip に入っています。
> DLL のソースコードは公開していません。

## 目次

[できること](#できること) ・ [動く環境](#動く環境) ・ [zip の中](#zip-の中) ・ [見本の動かし方](#見本の動かし方) ・ [使い方の流れ](#使い方の流れ) ・ [ライセンス](#ライセンス) ・ [ダウンロード](#ダウンロード) ・ [LUMINA Engine との関係](#lumina-engine-との関係) ・ [問い合わせ先](#問い合わせ先)

## できること

- 再生（ファイル・メモリから）: ループ・ループの位置・音量・ミュート・パン・フェード・シーク・速さと高さの変更
- 2 曲のクロスフェード（`VorbisCrossfade_*`）
- 効果音のプール（`VorbisSePool_*`）
- エンコード（float PCM → Ogg Vorbis。quality -0.1〜1.0。`VorbisEncoder_*`）

## 動く環境

| 項目 | 内容 |
|---|---|
| OS | Windows 10 / 11（x64） |
| 呼び出す EXE | 64 ビット（x64）で作ります（DLL は x64 だけ） |
| ランタイム | DLL は要りません（C ランタイムを静的リンク）。ビルド済みの見本の exe は Visual C++ 再頒布可能パッケージ（x64・最新版）が要ります |
| 置き場所 | 呼び出し元の EXE と同じフォルダ |

## zip の中

| 場所 | 中身 |
|---|---|
| `README.html` / `.txt`・`CHANGELOG.html` / `.txt` | はじめに読む説明・変更の履歴 |
| `html\USAGE.html` / `.txt` | 使い方（関数の一覧・見本の動かし方） |
| `html\LICENSE.html` / `.txt` | 使用許諾と、中で使う外のライブラリのライセンスの全文 |
| `bin\` | `mruvorbis.dll`・ビルド済みの見本 `mruvorbis_sample.exe`・`run_sample.bat` |
| `sample\` | 公開用のヘッダ（`include`）・見本のソース（`src`）・Visual Studio 2022 / 2026 のプロジェクト（`project\VC2022`・`VC2026`） |
| `GitHub版について.txt` | GitHub 版で外した物と、見本の動かし方 |

**GitHub の zip には、見本のサウンドのファイル（`bgm.ogg`・`se.ogg`）を入れていません。** 見本のサウンドの入った zip は、サイト（https://alcsoftlab.com/tools/mruvorbis）からダウンロードできます。DLL・見本の exe・ヘッダ・説明書は、サイトの zip と同じ物です。

## 見本の動かし方

1. zip を右クリック →「プロパティ」→「許可する」にチェックを入れてから解凍します。
2. 自分で用意したファイルを、次のどちらかの形で見本に渡します。
   - `bin` フォルダに次の名前で置いて、`run_sample.bat` をダブルクリックする
     - `bgm.ogg`: BGM
     - `se.ogg`: 効果音（S キー）
   - ファイルを `run_sample.bat` のアイコンにドラッグ＆ドロップする（コマンドプロンプトなら `mruvorbis_sample.exe bgm.ogg se.ogg` の形）
3. 見本のソースは `sample\src`、Visual Studio のプロジェクトは `sample\project\VC2022`（`.sln`）・`VC2026`（`.slnx`）にあります。

## 使い方の流れ

1. `LoadLibraryW(L"mruvorbis.dll")` で読み、`GetProcAddress` で関数を取ります。
2. `Vorbis_InternalInit()` → `VorbisPlayer_Create()` → `VorbisPlayer_LoadFile()` → `VorbisPlayer_Play()`
3. 終わる時は `VorbisPlayer_Destroy()` → `Vorbis_FinalizeAll()` → `FreeLibrary()` の順にします。

関数の宣言は zip の `sample\include` のヘッダに、関数の一覧は `html\USAGE.txt`（`.html`）にあります。

## ライセンス

- 無料で使えます。個人・法人を問わず、商用のアプリ・ゲーム・ツールへの組み込みもできます。
- DLL の改変・逆コンパイル・リバースエンジニアリング、DLL の単体または同梱での販売、許可の無い再配布はできません。
- 使用許諾の全文と、中で使う外のライブラリのライセンスの全文は [LICENSE](LICENSE) にあります（zip の `html\LICENSE.txt` と同じ物です）。
- このリポジトリと Releases の配布物は、オープンソースのライセンスではありません。GitHub の利用規約（D.5）により、公開のリポジトリは GitHub の上でほかの方が見ること・フォークすることができます。GitHub の機能の範囲で行われるこのコピーは、使用許諾の禁止に当たらないものとします。それ以外の場所への再配布は認めていません。

中で使う外のライブラリ（どれも BSD 3-Clause License）:

| ライブラリ | 版 |
|---|---|
| libvorbis・libvorbisfile | 1.3.7 |
| libogg | 1.3.5 |

Copyright (C) ALC Software Laboratory. All Rights Reserved.

## ダウンロード

| どこから | ファイル |
|---|---|
| このリポジトリの [Releases](../../releases)（v1.4.0.0） | `mruvorbis_1_4_0_0_GitHub.zip`（526,720 バイト。SHA-256 `814713c5a0718d2f36eeb0780bc7088453b1846219be283eb02d5819c900c0c7`） |
| サイト（見本のサウンドあり） | https://alcsoftlab.com/tools/mruvorbis |

同じ所にある `.sha256.txt` で、ファイルが壊れていないかを確かめられます（PowerShell の `Get-FileHash <zip> -Algorithm SHA256`）。

## LUMINA Engine との関係

LUMINA Engine はサウンドを `mruaudio.dll`（Ogg Vorbis と Opus を 1 本にまとめた物）で鳴らすので、mruvorbis.dll はエンジンには入りません。エンジンの外（制作者が作るアプリ・ツール）で使う単体の DLL です。

- LUMINA Engine（ノベルゲーム・ADV のゲームエンジン）のリポジトリ: https://github.com/eigoh0514/LUMINA-Engine
- LUMINA Engine のサイト: https://alcsoftlab.com/lumina/
- ほかの単体の DLL: [mruopus](https://github.com/eigoh0514/mruopus)・[mrutheora](https://github.com/eigoh0514/mrutheora)

## 問い合わせ先

このリポジトリでは Issues を受け付けていません。お問い合わせはサイトからお願いします。

- サイトの問い合わせ: https://alcsoftlab.com/contact

無料で提供する代わりに、サポートは行っていません。不具合のご報告は受け付けますが、対応を約束するものではありません。
