# cleanwork_site — 株式会社クリーンワーク（毛呂山町・エアコンクリーニング）

元々 index / about / voice / contact など複数HTMLに分かれていたクリーンワークのサイトを、
**1枚の `index.html`（タブ切替式SPA）** に統合したもの。

## 構成
- `index.html` — 全ページを内包する単一ファイル
- 6タブ：`home` / `service` / `price` / `about` / `voice` / `contact`
- ヘッダーメニュー・フッター・電話/LINE のフローティングCTAは全タブ共通（チャンク外）
- ページ切替は末尾の `<script>` 内 `go(id)` で `.page` の `active` を付け替え。切替時に先頭へスクロール

## 由来
| タブ | 元ファイル |
|---|---|
| home | index.html（トップ） |
| service | index.html のサービス節を元に構成（旧 service.html は未提供） |
| price | index.html の料金節を元に構成（旧 price.html は未提供） |
| about | about.html |
| voice | voice.html（お客様の声＋FAQ） |
| contact | contact.html |

## 差し替え前提のダミー
- 電話番号 `0000-00-0000`（全箇所）
- LINE リンク `href="#"`
- お問い合わせフォームは見た目のみ（送信処理は未連携）
- お客様の声・Before/After は構成イメージ（実データに差し替え想定）

## デザイン
- テーマ：ティール `#0E8C9B` × 柚子 `#F4B400`（毛呂山＝柚子の産地モチーフ）
- フォント：Zen Maru Gothic / Noto Sans JP / Inter
- 画像は未使用（全てインラインSVG）。外部アセット依存なし
