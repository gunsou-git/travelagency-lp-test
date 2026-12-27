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

## 検索エンジンにインデックスさせない設定

`<head>` に次の指定を入れています。

```html
<meta name="robots" content="noindex, nofollow, noarchive, nosnippet, noimageindex">
<meta name="googlebot" content="noindex, nofollow, noarchive, nosnippet, noimageindex">
<meta name="bingbot" content="noindex, nofollow, noarchive">
```

| 指定 | 意味 |
| --- | --- |
| `noindex` | 検索結果に表示しない |
| `nofollow` | ページ内のリンクをたどらない |
| `noarchive` | キャッシュを残さない |
| `nosnippet` | 検索結果に説明文を出さない |
| `noimageindex` | ページ内の画像を画像検索に出さない |

### 公開するときの注意

- **robots.txt でこのページを `Disallow` にしないでください。** クロールを止めると、検索エンジンが上の noindex を読めなくなります。そのため、URL だけが検索結果に残ることがあります。
- **サーバー側でもヘッダーを返すと確実です。** 例（Apache の `.htaccess`）：

  ```apache
  <Files "travel-agency-lp.html">
    Header set X-Robots-Tag "noindex, nofollow, noarchive"
  </Files>
  ```

  nginx の場合：

  ```nginx
  location = /travel-agency-lp.html {
    add_header X-Robots-Tag "noindex, nofollow, noarchive";
  }
  ```

- **noindex は、指示に従う検索エンジンにしか効きません。** 社外に見せたくない段階では、Basic認証などでパスワードをかけてください。
- **確認方法**：公開後、Google Search Console の「URL検査」で「noindex タグによって除外されました」と出ればOKです。

## 公開前に埋める項目

ページ内の `[ ]` は、社内で決まっていない条件の仮置きです。公開前に書き換えてください。

| 場所 | 仮置き |
| --- | --- |
| POINT 03 | `[請求書払いの条件：締め日・支払日]` |
| 安心して乗車できる仕組み | `[対象サービス・待機時間などの条件]`（安心プラン） |
| よくあるご質問 | `[手数料・NET料金の条件]` |
| よくあるご質問 | `[締め日・支払日・与信の条件]` |
| よくあるご質問 | `[海外の旅行会社様との契約・請求の条件]` |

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
