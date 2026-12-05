# 🎙️ オーディオスタジオ

ブラウザだけで動く、インストール不要の音声編集ツールです。音声ファイルはPCの外に送信しません。ネットを使うのはAI分離の部品とモデル（約170MB・初回のみ。以後はブラウザに保存）を取りに行くときだけです。

**公開URL:** https://choppermoon1623-tech.github.io/audio-studio/

## できること
- 波形編集（トリム／削除／無音挿入／逆再生）
- 無音の自動カット（インタビュー・朗読の「間」を詰める）
- 速度変更（声のまま）／ピッチ変更（速さそのまま）／テープ早回し式
- 音量・ノーマライズ・フェード・3バンドEQ・声くっきり・ノイズ除去
- ボーカルカット（カラオケ化）／ボーカル強調
- 楽器分離（ドラム／メロディ・オフラインOK）／AI4分離（ボーカル・ドラム・ベース・その他）
- マイク録音・WAV / MP3 書き出し・元に戻す／やり直す

## 使い方
`index.html` をブラウザ（Chrome / Edge 推奨）で開くだけです。GitHub Pages でもそのまま動きます。
MP3書き出しは同梱の `assets/lame.min.js` を使うので、`assets` フォルダも一緒に置いてください（ネット不要）。

## 使っているもの
- MP3エンコーダ：[lamejs](https://github.com/zhuker/lamejs)（LAME の JavaScript 版・LGPL）。`assets/lame.min.js` はそのままの別ファイルで同梱（`assets/LICENSE-lame.txt`）。LAME: https://lame.sourceforge.io/
- AI分離：[demucs-web](https://www.npmjs.com/package/demucs-web)・onnxruntime-web（CDNから読み込み）

---
作成: H.M（中学校 技術科教員）／教育目的で自由にご利用・改変いただけます。
