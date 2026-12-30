# 世界に1脚の椅子(sekai-no-isu、仮の名前)

## 概要
世界に1脚しかない椅子を、知らない人同士で取り合う Web ゲーム。座れるのは1人だけ。誰でもどかせる。座っていた時間と「世界で何人目か」が記録になる。
アイデアの元: life の `05-ideas/idea-game-trend-harness.md`

## 技術スタック
HTML + JavaScript(ビルドなし)、Three.js、Cloudflare Workers + Durable Objects(WebSocket)

## 構成
- `public/` 画面。`public/room.js` は椅子のルールだけ(サーバー・練習モード・テストで共用)
- `src/worker.js` サーバー。椅子の状態は Durable Object 1つだけが持つ
- `test/` ルールのテスト

## コマンド
- 起動: `npm run dev` → http://localhost:5190
- テスト: `npm test`
- 公開: `npm run deploy`(Cloudflare へのログインが必要。本人が行う)

## ルール
- 本名の名字・勤務先の社内情報・秘密情報を入れない(public リポジトリ)
- main に直接 push しない(ブランチ → PR → 本人がマージ)
- レビューは `~/.claude/agents/` の reviewer-* を使い、important だけ直す
- X への投稿は本人がする
- いない人をいるように見せない。人数・記録は本物だけ。CPU は練習モードだけに出し、「練習」と表示する

## 今の状態
試作を作成中

## 次にやること
iPhone 2台で取り合って面白いか確かめる → 名前を決める → 公開
