# サイモン・セッズ（色）

- **スラグ**: simon-says-colors
- **カテゴリ**: O:games
- **配分バケット**: 遊び (cycle 2026-05-28 5/5)
- **スコア**: F=10 N=6 V=7 FUN=9 R=1 / 総合=8.6

## 機能要旨

定番「サイモン」型記憶ゲーム。4 色パッド（赤=C4 / 青=E4 / 緑=G4 / 黄=B4）が順番に光る + Web Audio API で正弦波音階を鳴らす → プレイヤーが同じ順序を再現 → 正解で 1 段階長くなる → 失敗で sawtooth エラー音 + ゲームオーバー。最高レベルは localStorage に保存。

## 使い方

1. 「START」ボタンで開始（pulse アニメで視覚誘導）
2. 中央オーブが「WATCH」中はパッドが順番に発光 + 音を鳴らす
3. 「GO」表示でプレイヤー番 → パッドをクリック / Enter / Space / キー（1-4）で再現
4. 全パターン正解 → 「OK!」→ 次のレベルへ自動進行（シーケンス +1、表示速度わずかに加速）
5. 失敗 → 低音 sawtooth エラー音 + 「X」表示 + ゲームオーバー
6. 最高レベルは localStorage に自動保存（更新時のみ）
7. 「STOP」で中断、「記録リセット」で最高記録消去

## 操作キー

- 1 = 赤 / 2 = 青 / 3 = 緑 / 4 = 黄
- Enter / Space = フォーカス中のパッド押下

## 音階

- C4 (261.63 Hz) / E4 (329.63 Hz) / G4 (392.00 Hz) / B4 (493.88 Hz)
- 波形: 正弦波（sine）・ADSR 風 exponentialRamp 0.18 ピーク
- エラー音: 110 Hz sawtooth, 0.6 秒減衰

## localStorage キー一覧

- `simon-says-colors:bestLevel` — 最高到達レベル（数値文字列）

## ビジュアル要件 (v1.2)

- zinc-900 ベース + indigo/red 多層 radial 発光背景
- 各パッドは内側影 + flash 時に色別の強い glow（box-shadow 60px）
- パッドは円形に近い角丸（border-radius 80% 70%）
- flash 時 brightness 2 + saturate 1.4 + scale 1.05
- START ボタンに amber pulse アニメ（ring）
- 中央オーブで状態（SIMON/WATCH/GO/OK!/X）切替

## アクセシビリティ最低限 (v1.2)

- 全パッド `role="button"`・`tabindex="0"`・`aria-label`
- 全 button に `aria-label`
- ステータス + レベル + 最高記録領域は `aria-live="polite"`
- Enter / Space + 数字キー（1-4）で操作可
- escapeHtml() を utility としてロード（動的文字列出力用）

## 倫理ガード

- 賭博・暴力・点滅過剰演出なし（flash 時間 280-550ms に制限）
- Web Audio 音量は 0.18 ピーク（過大音回避）

## 外部依存

- Tailwind CDN のみ
- Web Audio API（ブラウザ標準）
- システムフォントスタック
- 外部 API・画像なし

## 起動方法

`index.html` をブラウザで開く。ブラウザの音声再生制限があるため、最初に START ボタン押下で AudioContext が起動する。
