# mruvorbis.dll 変更の履歴

Copyright (C) ALC Software Laboratory. All rights reserved.

## v1.5.0.0 (2026-12-26)

前の版: v1.4.0.0（2026-12-20 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.5.0.0 に変更。<br>（LUMINA Engine 1.5.0 にそろえた。Vorbis_GetVersionString などが返す版の文字の数も 1.5.0.0 になる）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.4.0.0 と同じです。公開 C API ヘッダ（sample\include）は変えていません。
- 見本の exe（bin）は 1.4.0.0 の物のままです。1.4.0.0 の見本の exe で 1.5.0.0 の DLL を読み込めることを確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.4.0.0 (2026-12-20)

前の版: v1.3.0.0（2026-12-19 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.4.0.0 に変更。<br>（LUMINA Engine 1.4.0 にそろえた。Vorbis_GetVersionString などが返す版の文字の数も 1.4.0.0 になる）
- html\LICENSE.txt・LICENSE.html に、使っている外のライブラリ（libvorbis・libvorbisfile・libogg）のライセンスの全文を入れた。<br>（前は免責の文が途中までで、libogg は「上と同じ」としか書いていなかった）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.3.0.0 と同じです。公開 C API ヘッダ（sample\include）は変えていません。
- 見本の exe（bin）は 1.3.0.0 の物のままです。1.3.0.0 の見本の exe で 1.4.0.0 の DLL を読み込めることを確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.3.0.0 (2026-12-19)

前の版: v1.2.0.0（2026-12-13 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.3.0.0 に変更。<br>（LUMINA Engine 1.3.0 にそろえた。Vorbis_GetVersionString などが返す版の文字の数も 1.3.0.0 になる）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.2.0.0 と同じです。公開 C API ヘッダ（sample\include）は変えていません。
- 見本の exe（bin）は 1.2.0.0 の物のままです。1.2.0.0 の見本の exe で 1.3.0.0 の DLL を読み込めることを確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.2.0.0 (2026-12-13)

前の版: v1.1.0.0（2026-11-28 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.2.0.0 に変更。<br>（LUMINA Engine 1.2.0 にそろえた。Vorbis_GetVersionString などが返す版の文字の数も 1.2.0.0 になる）
- 公開 C API ヘッダ（sample\include\VorbisDllExports.h）に、LuminaPlugin_GetInfo の宣言と、答えの形 LuminaPluginInfo を足した。<br>（DLL が出しているのは 1.1.0.0 から。今まではヘッダに無く、説明書だけに書いていた。ほかの mru の公開ヘッダと一緒に読んでも宣言は 1 度だけ入る）
- 見本の exe（bin の \*_sample.exe）を作り直した。<br>（LuminaPlugin_GetInfo で読んだ DLL の名前と版も出すようにした。sample\src の \*_sample.cpp）

### バグ修正等の項目

- 再生中に音の出力の機器が替わって形（チャンネル数・float/16 ビット）が変わると、古い 1 コマの大きさのまま<br>Windows の音の受け皿へ書き、受け皿の外を壊すことがあったのを修正。<br>（USB・HDMI の機器の抜き差しで起きる。回すたびに今の形から大きさを取り直す）
- VorbisSePool_Init に 0 以下の数を渡すと範囲の外を読んでいたのを修正。<br>（1〜256 に丸める）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.1.0.0 と同じです。公開 C API ヘッダ（sample\include）は宣言を足しただけで、今までの宣言は変えていません。
- 1.1.0.0 の見本の exe を 1.2.0.0 の DLL で動かして確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.1.0.0 (2026-11-28)

前の版: v1.0.2.0（2026-10-25 公開）

### 機能追加・改良等の項目

- LUMINA Engine のプラグインの共通の関数 LuminaPlugin_GetInfo() を追加。<br>（名前 "mruvorbis"・種類 "mru"・版・要るエンジンの版を返す。エンジンが読み込むときの確認に使う物で、ふつうは呼ばなくてよい）

### 仕様変更等の項目

- LUMINA Engine の音のプラグイン mruaudio.dll と同じソースから作るように変更。<br>（LUMINA Engine 1.1.0 からは、エンジンには mruaudio.dll が入り、mruvorbis.dll は入らない。本 DLL は、エンジンの外（制作者が作るアプリ・ツール）で使う単体の物）
- バージョン情報（ファイルの版・製品の版）を 1.1.0.0 に変更。<br>（LUMINA Engine 1.1.0 にそろえた）
- 見本の exe（bin の \*_sample.exe）を Visual Studio 2026 で作り直した。<br>（前の exe に入っていた、作った PC のフォルダーの名前を外した。見本の exe には Visual C++ 再頒布可能パッケージ（x64・最新版）が必要）

### バグ修正等の項目

- Vorbis_WriteOggFileFromPacketsW が C++ の名前で書き出されていて、GetProcAddress で名前から取得できなかったのを修正。<br>（1.0.2.0 の既知の不具合。C の名前で書き出す。序数は前と同じ 1）
- VorbisPlayer_SetPan の左右がモノラルの曲に効いていなかったのを修正。<br>（ステレオの曲だけだった。NaN を渡すと音が壊れていたのも、中央として扱うように修正）
- Vorbis_GetVersionString が DLL の版と違う "v1.0.2.0" を返していたのを修正。<br>（"mruvorbis.dll v1.1.0.0 (libvorbis, contract-driven)" を返す。文字の形は同じで、数だけ変わる）
- Vorbis_GetBuildInfo が、ビルドした日の直書き "mruvorbis build 2026-10-25" を返していたのを修正。<br>（Opus_GetBuildInfo と同じく版の文字を返す: "mruvorbis.dll v1.1.0.0 SIMD=…"。SIMD の所は今までどおり）
- 見本の exe で、日本語を含む行（DLL の版の文字・ビルド情報など）が途中で切れて出ていたのを修正。<br>（見本のソースで、wmain の頭で setlocale(LC_ALL, "") を呼び、wchar_t の文字を %ls で出すようにした。sample\src の \*_sample.cpp）

### 説明書の修正

- LICENSE・README のライブラリの版を、同梱の物に合わせた。<br>（libvorbis 1.3.7・libogg 1.3.5）
- USAGE に LuminaPlugin_GetInfo を追加し、Vorbis_WriteOggFileFromPacketsW の既知の不具合の注意を外した。README・USAGE に LUMINA Engine との関係（mruaudio.dll）を追記。
- 使用許諾（LICENSE）の文言を、LUMINA Engine 本体の利用条件と同じ呼び方にそろえた。<br>（「作者」→「当方」、「ユーザー」→「本 DLL を使う方」など。許諾・禁止・免責の中身は変えていない。同梱ライブラリのライセンス文はそのまま）

### 今までの使い方のままで動くか

- 1.0.2.0 にあった関数は、名前・引数・戻り値の型がすべてそのままです。<br>（Vorbis_WriteOggFileFromPacketsW だけ、書き出す名前が C の名前に変わりました）
- 公開 C API ヘッダ（sample\include\VorbisDllExports.h）は 1.0.2.0 と同じです。
- GetProcAddress で名前から取得する使い方（見本と同じ使い方）は、そのまま動作します。1.0.2.0 の見本の exe を 1.1.0.0 の DLL で動かして確認しました。
- 関数の序数は 1.0.2.0 と同じです。<br>（1〜69 はそのまま。追加した LuminaPlugin_GetInfo は最後の 70）
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.0.2.0 (2026-10-25)

前の版: v1.0.0.0（2026-03-20 公開）

### 機能追加・改良等の項目

- ループの始点・終点を曲のサンプル数で指定する関数 VorbisPlayer_SetLoopPoints(h, start, end) を追加。（LoadFile の後・Play の前に呼ぶ。曲のタグより優先）
- 再生速度と音の高さを別々に変更する関数 VorbisPlayer_SetTempoPitch(h, tempo, semitones) を追加。

### 仕様変更等の項目

- ループ再生（SetLoop(TRUE)）のとき、曲のコメント LOOPSTART・LOOPLENGTH・LOOPEND があれば、その範囲でくり返すように仕様変更。<br>（タグを持つ曲だけ、くり返す範囲が「曲全体」から「タグの範囲」に変わる。タグの無い曲は今までどおり）
- C ランタイムを静的リンクに変更。別途 Visual C++ 再頒布可能パッケージを入れなくても動作するようにした。
- バージョン情報の説明・製品名を LUMINA Engine のものに変更。Vorbis_GetVersionString は "v1.0.2.0" を返す。

### バグ修正等の項目

- StartFadeIn / StartFadeOut が音量に反映されていなかったのを修正。（フェードアウトしても音が小さくならなかった）
- WASAPI 共有モードで曲と機器の周波数が違うとき（例: 44.1kHz の曲を 48kHz の機器で）、約 9% 速く・高く再生されていたのを修正。
- VorbisPlayer_GetPositionMs が先へ進みすぎ、ときどき 90ms ほど飛んでいたのを修正。（実際に鳴った位置を返す）
- 一時停止しても、溜めてあった分の音が鳴り続けていたのを修正。
- シーク時に前の位置の音が残ったり、継ぎ目で「ぷつっ」と鳴ったりしていたのを修正。
- 再生中にシークすると強制終了することがあったのを修正。（繋がった Ogg でチャンネル数が変わると範囲外を読んでいた）
- 壊れたファイルを読み込むと、読み直しをくり返して処理が止まらなくなっていたのを修正。
- エンコーダのヘッダの取り出しで、メモリの確保に失敗すると強制終了していたのを修正。

### 説明書の修正

- USAGE の表に、載っていなかった関数（GetTotalSamples・クロスフェードの Pause / SetVolume / GetVolume / GetPositionMs・SePool の SetVolume / GetVolume・Encoder の FreeBuffer / GetLastError / DumpState・デバッグ用の関数）を追加。
- VorbisPlayer_IsPaused の説明を「停止中」から「一時停止中」に修正。

### 既知の不具合

- Vorbis_WriteOggFileFromPacketsW は C++ の名前で書き出されているため、GetProcAddress で名前から取得できません。（1.0.0.0 から同じ）

### 今までの使い方のままで動くか

- 1.0.0.0 にあった関数は、名前・引数・戻り値の型がすべてそのままです。（追加のみ。削除した関数・形を変えた関数はありません）
- GetProcAddress で名前から取得する使い方（見本と同じ使い方）は、そのまま動作します。1.0.0.0 の見本の exe を 1.0.2.0 の DLL で動かして確認しました。
- 関数の並び（序数）は名前の順のため、追加した関数より後ろの序数がずれています。序数で取得している場合だけ、取得し直しが必要です。
- DLL は x64 のみです。（1.0.0.0 も x64 のみでした。説明書の「x86」の記述を修正）

## v1.0.0.0 (2026-03-20)

- 初版公開。

ALC Software Laboratory
