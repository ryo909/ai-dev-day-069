# Day069 Story — Snack Vote Receipt

## Why
毎日使う小さな課題を、1ページで即解決できる形にしたかったため。

## Requirements
- Webブラウザだけで完結すること
- 1画面で主要操作が終わること
- GitHub Pagesで公開できること

## Design highlights
- Day069専用にテーマをseed固定して再生成時の見た目を安定化
- utility用途に寄せた単機能UIで迷いを減らす
- 出力をそのまま再利用できるテキスト構造
- Family: snack_vote_fun
- Mechanic: fun_card_mix
- Input/Output: receipt_items -> receipt_card
- Audience Promise: 軽い投票をそのまま買い物メモにできる。
- Publish Hook: 候補と票を入れると、買う物と惜しかった物がレシート風にすぐ出る。
- Complexity Tier: small
- Selected components: none
- Complexity hint: Implement the locked brief with one clear hero interaction and keep the main screenshot readable.

## Trade-offs / Known issues
- ローカル保存機能は未実装
- 複雑な入力バリデーションは最小限

## Next ideas
- 履歴保存
- プリセット追加
- エクスポート形式拡張

## Social copy
Day069｜おやつ投票レシート
おやつ投票レシートを作るためのツールです。
