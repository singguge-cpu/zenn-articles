---
title: "依存ゼロ・DBゼロで作る「2027年賀インタラクティブ花火カード」— Canvas物理とBase64URL共有・単一HTML書き出し"
emoji: "🎆"
type: "tech"
topics: ["javascript", "canvas", "html5", "個人開発", "フロントエンド"]
published: true
---

2027年まであと数日。フレームワークなし・外部ライブラリゼロ・データベースゼロで、スマホから夜空をタップして花火と願い事ランタンを飛ばせる「2027年賀カウントダウンカード」を作りました。

- 🌸 **日本語・桜テーマ デモ**：https://hanabi-2027-977732096673.us-east1.run.app/?lang=ja&theme=sakura
- 🛠️ **10秒カスタマイズ編集スタジオ**：https://hanabi-2027-977732096673.us-east1.run.app/studio

## 設計のポイント

1. **DBゼロの永久カスタムURL**：名前・メッセージ・4テーマ設定をすべて UTF-8 → Base64URL エンコードして `#c=...` ハッシュに埋め込むため、サーバーDB負荷ゼロで無限のカスタムURLを発行可能。
2. **高DPI Canvas 物理花火 ＋ Web Audio 合成音**：通常弾・リング弾・パラメトリック曲線のハート弾を描画し、外部MP3なしで `AudioContext` の優しいチャイム音を合成。
3. **オフライン単一HTML書き出し**：編集UIを除いた完全自己完結HTMLをブラウザ上の `Blob` から1クリックでダウンロードでき、受け取った相手がオフラインでも永久保存できます。

## 4テーマ＆完全ソースコード一式（商用・ギフト利用可）
4テーマのプリビルドカード＋オフライン編集スタジオ＋デプロイ可能な完全ソース一式は Gumroad でも公開しています：
- [Hanabi 2027 Complete Kit（日・英・中3言語対応 / $4.99）](https://singguge.gumroad.com/l/hanabi-2027-kit)

- 🦋 **最新アップデート（Bluesky）**：https://bsky.app/profile/wangshirun.bsky.social
- 🛍️ **その他2027年オフラインツール一覧（Gumroad）**：https://singguge.gumroad.com

---
_Updated: 2026-12-27_
