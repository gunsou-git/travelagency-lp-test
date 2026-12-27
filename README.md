# 旅行会社様向けLP（travel-agency-lp.html）

旅行会社・ツアーオペレーター向けに、ニアミーの次の3サービスを案内するランディングページです。

- 空港送迎（シェア）
- 空港送迎（貸切）
- 時間貸切

デザインは自治体向けページ（https://corp.nearme.jp/partners/ ）の構成をもとに、NearMe Design System の色・文字・ボタンの決まりに合わせています。

## ファイル

| ファイル | 内容 |
| --- | --- |
| `travel-agency-lp.html` | LP本体。CSS とロゴ（SVG）を埋め込んであり、このファイルだけで表示できます。外部の画像・フォント・スクリプトは読み込みません |
| `index.html` | トップURLからLPへ移動させるページ |
| `sitemap.xml` | 検索エンジン向けのサイトマップ |
| `_config.yml` | README を公開サイトに出さないための GitHub Pages の設定 |
| `README.md` | このファイル |

## 見かた

`travel-agency-lp.html` をブラウザで開いてください。PC幅（1280px）とスマホ幅（390px）で、表示崩れと横スクロールがないことを確認しています。

## ページ構成

1. ヘッダー（ロゴ・お問い合わせボタン）
2. ファーストビュー（3サービス、空港送迎の累計140万人以上の乗車実績）
3. 旅行会社様のお悩み
4. POINT 01〜03（シェア乗りと貸切／時間貸切／旅行会社様専用の管理画面）
5. 3つのサービスの説明
6. 主な対応空港
7. 安心して乗車できる仕組み（安心プラン、乗車案内メール、多言語対応）
8. ご利用開始までの流れ
9. よくあるご質問
10. お問い合わせ（`#contact`）
11. フッター

## 検索エンジン向けの設定（SEO）

検索結果に表示する設定です（2026-12-27 に noindex から変更）。

- `<head>`：title、description、robots（`index, follow`）、canonical、OGP、構造化データ（会社・サービス）
- `sitemap.xml`：Google Search Console で送信してください
- 公開URL：https://gunsou-git.github.io/travelagency-lp-test/travel-agency-lp.html

**URL を変えるとき**は、`travel-agency-lp.html`（canonical・og:url・構造化データ）、`index.html`、`sitemap.xml` の URL を書き換えてください。

**検索から外すとき**は、robots の `index, follow` を `noindex` に変えてください。robots.txt で止めると noindex が読まれないので、使わないでください。

## 公開内容の確認

決まっていない条件は「お問い合わせ時／お打ち合わせ時にご案内します」としています。決まったら具体的な内容に書き換えてください。

- 請求書払いの締め日・支払日・与信
- 安心プランの対象サービス・待機時間
- 手数料・NET料金
- 海外の旅行会社様との契約・請求

あわせて、次の内容が現在の運用と合っているか確認してください。

- 主な対応空港（羽田・成田・関西・伊丹・中部・新千歳・福岡・那覇）
- 乗車案内メール、対応言語（日本語・英語・中国語・韓国語）
- 「2営業日以内に担当者からご連絡します」という返信の目安

## お問い合わせボタン

ボタン（3か所）を押すと、次の Google フォームが新しいタブで開きます。

https://docs.google.com/forms/d/e/1FAIpQLSeWeDErUKLG2LrNU-3RZR8VerpL6jrPxVQhpihnXhca6Pcowg/viewform

フォームを変えるときは、`travel-agency-lp.html` 内の3か所の `href` を差し替えてください。

## デザインの元データ

Claude の Design キャンバス「旅行代理店向けLP」が元のデザインです。
https://claude.ai/artifact/9Ze6SuJVb1meKU3UVC1orH

キャンバスでは、NearMe Design System のボタン（CommonButton）を使っています。HTML 版では、同じ見た目の `<a class="btn">` に置き換えています。

## デザインの決まりごと（NearMe Design System）

| 用途 | 色 |
| --- | --- |
| 主役・ボタン | `#784bc8` |
| 見出し・濃い面 | `#37194b` |
| 文字 | `#262626`（補足は `#555555`） |
| 淡い面 | `#f9f7fc`、`#f4eeff` |
| 線 | `#d9d9d9` |

- 強い色で塗るのは主ボタンだけにしています。紫の帯の上では、淡紫のボタンを使っています。
- ロゴは白抜きの公式ロゴ（`brand_logo.svg`）です。紫など濃い背景の上でだけ使い、色や形は変えないでください。
- 絵文字・グラデーションは使っていません。
