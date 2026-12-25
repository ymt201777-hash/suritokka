# 犬山数学理科特化塾 ウェブサイト

塾の公式サイト。素の HTML / CSS / JavaScript のみで作られています。

## 前提

- **ビルド工程なし**。npm もフレームワークも使っていません。HTML を直接編集します
- **各ページが自己完結**しています。CSS は各 HTML の `<style>`、JS は `<script>` に内蔵。共通の外部ファイルは使いません
- `style.css` と `main.js` は**どの HTML からも読み込まれていない残骸**です。編集しても本番に影響しません
- ファイルは LF で保存され git が CRLF に変換します。`LF will be replaced by CRLF` の警告は正常です

## デプロイ

master ブランチに push すると Vercel が自動デプロイします。ステージング環境はありません。

`vercel.json` で `cleanUrls: true` にしているため、**内部リンクは `.html` を付けずに書きます**（`/courses`、`/booking` など）。

旧 `/access` と `/gallery` は `vercel.json` の redirects で `/inuyama` に 301 転送しています。

校舎ページは `inuyama.html` と `iwakura.html` の2枚構成で、互いのページ末尾からリンクし合っています。片方を編集したらもう片方のナビ・共通CSSも揃えてください。

校舎ページには講師セクションがあります（犬山校は3名を薄く、岩倉校は室長を厚めに）。**正式なプロフィールは `instructors.html` に一本化**し、校舎ページ側は肩書と1〜2行に留めてください。学歴や実績を更新するときは `instructors.html` が正、校舎ページは要約です。

## ページ構成

| ファイル | 内容 |
|---|---|
| `index.html` | トップ |
| `instructors.html` | 講師紹介 |
| `results.html` | 合格実績・体験記 |
| `courses.html` | 通常授業 |
| `intensive.html` | 季節講習 |
| `inuyama.html` | 犬山校（授業と自習の拠点。写真・住所・地図） |
| `iwakura.html` | 岩倉校（超集中自習室。写真・住所・地図） |
| `legal.html` | 特定商取引法表記 |
| `kokugo.html` | 共通テスト国語対策講座（案内＋申込フォームを1枚に内蔵） |
| `setsumeikai.html` | 中学生向け入塾説明会（案内＋申込フォームを1枚に内蔵） |
| `booking.html` | 無料体験予約フォーム |
| `apply.html` | 季節講習 申込フォーム |
| `apply-complete.html` | 申込完了ページ |
| `intensive-template.html` | 季節講習ページの雛形（gitignore 済み・ローカル専用） |
| `lp/inuyama.html` | Meta広告の飛ばし先LP（犬山校）。`/lp/inuyama` |
| `lp/iwakura.html` | Meta広告の飛ばし先LP（岩倉校・自習室）。`/lp/iwakura` |

## フォーム（サーバーレス構成）

`booking.html` と `apply.html` は **EmailJS + Google Apps Script** で動いています。

- EmailJS を CDN から読み込み、塾宛と申込者宛の2通を送信
- GAS の Web アプリ URL へ POST してスプレッドシートに記録
- キーや URL は各 HTML の `<script>` 冒頭に定数として直書きされています
- 本番の GAS コードは Google 側にあります。リポジトリの `gas-script.gs` は gitignore 対象のローカルメモです

### 自動返信メールの文面（`MAIL_TEXT`）

申込者宛の自動返信は EmailJS のテンプレート（`template_x1xi9dh`）が土台で、**可変の文言は `apply.html` / `kokugo.html` 末尾の `MAIL_TEXT` から差し込みます**。講習ごとに書き換えるのはこちらで、テンプレートは触りません。

| キー | 差し込み先 |
|---|---|
| `payment` | お支払いについて |
| `transfer_deadline` | 振込期限（塾生以外の受付がある回のみ） |
| `cancel` | キャンセルについて |
| `meeting` | 対策面談について（空なら枠ごと消える） |
| `capacity` | 注意事項の定員の行 |
| `material` | 注意事項の購入必要教材の行（空なら行ごと消える） |

`material` を `''` にすると、自動返信メールの1行と `/apply-complete` の教材案内が**両方**消えます（`hide_material` を同じ値から自動で組み立てているため）。**購入必要教材のない講習では、ここを空にしてください。**

塾生以外の「基本料金 20,000円」と、そこに含まれる自習室の利用期間（例：12月19日〜1月17日）は、`MAIL_TEXT` ではなく **EmailJS のテンプレート側に直書き**されています（申込者宛 `template_x1xi9dh`・塾宛 `template_e6nv6f4` の両方）。**塾生以外を受け付ける講習では、期間がその回のものになっているか確認してください。**

### 定員（`CAPACITY`）

`apply.html` は、定員（`CAPACITY`、現在12）に達した講座のカードを「定員に達しました。」と表示して選べなくします。

**現在は手動運用です。** 塾長から「◯◯が定員に達した」と連絡が来たら、`COURSES` のその講座に `full: true` を書いて push します。

自動で締め切る仕組みも入っていますが、`AUTO_CAPACITY = false` で止めています。GAS に `doGet` を足したら `true` にします。自動にした場合の動きは以下のとおりです。

- 人数はページを開いたときと送信の直前に、GAS の `doGet`（`?action=counts&session=<SESSION_LABEL>`）から取得します。返り値は `{"ok":true,"counts":{"kyotsu-ia":11,...}}`
- GAS 側はスプレッドシートのうち `SESSION_LABEL` と一致するセルを含む行を対象にして、講座 id（`kyotsu-ia,kyotsu-iib` のようなカンマ区切りのセル）を数えています。キャンセルが出たら行を消せば枠が戻ります
- 送信直前に定員に達していた講座は選択を外し、送信を止めて案内を出します
- 取得に失敗したときは定員チェックをせず、全講座を選べるままにします（フォームを止めないため）
- 自動にしても、`full: true` を書けば人数に関係なく手で締め切れます

### honeypot の扱い

スパム対策の honeypot 項目がありますが、**値が入っていても送信をブロックしません**。GAS 側でスパム疑いフラグを立てて記録します。パスワードマネージャの自動入力で正規の申込が誤ってブロックされた経緯があるため、この方針を変えないでください。

### プレビューモード（`?preview=1`）

`apply.html` と `kokugo.html` は URL に `?preview=1` を付けると、受付開始前でもフォームを表示できます（公開前の見た目チェック用）。

**プレビューでは EmailJS も GAS も呼びません。** `sendEmails()` と `sendToGAS()` の先頭で `IS_PREVIEW` を見て止めています。

以前はプレビューのバナーに「EmailJS / GAS 未接続」と書いてあるだけで**実際には送信していました**。そのため動作確認のたびに、申込者宛メール（存在しないテスト用アドレス宛なので差し戻しが届く）・塾長宛の通知メール・スプレッドシートのテスト行が発生していました。**この2つのガードを外さないでください。**

## 季節講習の運用

季節講習は毎回同じフォーマットです。

1. `intensive-template.html` をベースに `intensive.html` を作る
2. `apply.html` の `COURSES` 配列を、その講習の講座一覧に書き換える

`intensive.html` 末尾の JS に運用フラグが2つあります。

- `MANUAL_OPEN` — 申込ボタンを表示するかどうか
- `CLOSED` — `true` にすると「◯◯講習の申込は終了しました。」というクリック不可の表示に差し替わる

### 公開の3つの状態

| 状態 | `vercel.json` の redirects | ナビの「季節講習」 |
|---|---|---|
| 全公開（**現在この状態**） | なし | 入れる |
| 直リンクのみ | なし | 入れない |
| 到達できない | `/intensive` `/apply` をトップへ一時転送（`permanent: false`） | 入れない |

**直リンクのみ**は、塾生限定の講習で使います。ページは生きているので URL を知っている人は開けますが、サイトを辿って来ることはできません。LINE などで URL を直接案内します。この状態では `sitemap.xml` に `/intensive` を載せません（`/kokugo` と同じ扱い）。

講習が終わったら、ページは残したまま**到達できない状態**にします。ファイルは消しません。次の講習で中身を書き換えて再公開します。

### 全公開に切り替える手順

1. `vercel.json` の redirects に `/intensive` と `/apply` が残っていたら削除
2. 全ページのナビに「季節講習」を戻す（PC・スマホの2箇所ずつ）

```html
<!-- nav-links の中、「通常授業」の次 -->
    <li><a href="/intensive">季節講習</a></li>

<!-- mobile-menu の中、「通常授業」の次 -->
  <a href="/intensive">季節講習</a>
```

3. `sitemap.xml` に `/intensive` を追加する
4. `intensive.html` の中身を新しい講習に更新し、`CLOSED` を `false` に戻す

## 通常授業の時間割（`courses.html`）

時間割は画像ではなく、`courses.html` 末尾の JS にある `SLOTS`（左端の見出し）と `TIMETABLE`（曜日ごとの講座）から生成しています。**講座の追加・変更はこの2つを書き換えるだけ**です。スマホでも PC と同じ表を、画面幅に収まるよう縮めて出します（時刻は2行に折り、補足の `( )` と【】は外します）。講座名は末尾の教科名（数学・英語・文法など）の前でだけ折り返すので、5文字を超える名前を足したらスマホで崩れていないか確認してください。

- 月〜日を1枚の表に並べます。平日と土日を別の表に分けると数学・英語中心の塾に見えてしまうため、分けない方針です
- 土日は左端の時間帯と時刻が違うので、1コマずつ `time` を書きます（【】付きで表示）。1行目は土日だけが使う行です
- 授業のないコマは `null`（斜線になります）
- `subject` で色分け（`math` `english` `science` `japanese`）。教科を増やすときは CSS に `.tt-◯◯` の背景色を足します
- 時間割を変えたら、同じページの「講座一覧」も揃えてください（共テ国語は期間限定の講座なので、一覧には載せていません）
- 以前の時間割画像 `schedule.png` は、どこからも読み込んでいませんが念のため残しています

## 単発の曜日講座（`kokugo.html`）

季節講習とは別枠の、通常授業扱いで開講する曜日固定の講座です。**案内と申込フォームを1枚のページに内蔵**しています（`/apply` は使いません）。

- EmailJS / GAS は `apply.html` と同じキー・同じ送信先を流用。`session_label` で講習の申込と区別します
- 末尾の JS に `MANUAL_OPEN` と `CLOSED` の運用フラグがあります（`intensive.html` と同じ意味）
- 送信後は `/apply-complete` へ遷移します。`apply-complete.html` は `total_label` `total_text` `back_url` `back_label` `hide_material` が申込データに入っていればそれを優先します（月額制の講座や、購入必要教材のない講座のため）
- **EmailJS の自動返信テンプレートは季節講習と共用**です。注意事項の文面は `MAIL_TEXT` から差し込むので、講習ごとにテンプレートを触る必要はありません

## 入塾説明会（`setsumeikai.html`）

2027年1月24日の中学生向け入塾説明会のページです。

- EmailJS（塾宛・申込者宛）と GAS は `apply.html` と同じものを使います。申込者宛テンプレート `template_x1xi9dh` は、`is_event` に値があると説明会用の本文、なければ従来の講習用の本文になります。説明会側の可変文言は `EVENT_PLACE` / `EVENT_NOTES` です
- 「教科担当講師」の欄は `instructors.html` の要約です。経歴を変えたらこちらも揃えてください
- 塾宛テンプレートにはご連絡事項の欄がないため、`course_list` の末尾に入れて送っています
- 会場は203・204号室で、説明会と自習室の部屋割りは申込の「自習室の体験」の人数を見て決めます。ページには部屋割りを書きません
- 個別相談は先着順です。講習と同じスプレッドシートの「個別相談予約」タブが正で（GAS は `?action=consult_slots` で埋まった枠を返し、`action: 'reserve_consult'` の POST で枠を押さえる）、行を消すと枠が戻り、「時間」列に `15:30〜15:45` の形で書き足すと埋まります。枠を変えるときは ページと GAS の `CONSULT_SLOTS` を両方直します
- **現在は直リンクのみ（講師の確認中）**。トップからのリンクなし・sitemap なし・`noindex` です。全公開するときは「説明会ページを直リンクのみにする」コミットを `git revert` すると、トップの案内リンク・sitemap・noindex 解除がまとめて戻ります（この行も消えます）
- 終了後は `CLOSED = true` にし、`index.html` の案内リンク（`.event-band`）を外します
- `?preview=1` のとき、または suritokka.com 以外のドメインでは、メール送信・記録・計測をしません

## SEO / OGP

全ページの `<head>` に以下を入れています。**新しいページを作るときは忘れずに追加してください。**

- `meta name="description"`
- OGP（`og:title` `og:description` `og:url` `og:image` ほか）と `twitter:card`
- `link rel="canonical"`
- パンくずの JSON-LD（`BreadcrumbList`。トップ以外の全ページ）

URL は `https://www.suritokka.com` を基準に、`.html` なしの絶対URLで書きます。OGP画像は全ページ共通で `/ogp.jpg`（1200×630）です。

### 構造化データ（JSON-LD）

| ページ | 入っているもの |
|---|---|
| 全ページ（トップ以外） | `BreadcrumbList` |
| `index.html` | `EducationalOrganization`（塾そのもの）＋ `WebSite`。両校舎を `department` で参照 |
| `inuyama.html` `iwakura.html` | 校舎（`EducationalOrganization` ＋ `LocalBusiness`）。座標・地図リンク・営業時間つき |
| `instructors.html` | 講師3名の `Person` |
| `courses.html` | 講座一覧の `ItemList`（各 `Course`） |

塾の情報は `index.html` の `#organization` が正で、他のページはそこを `@id` で参照しています。**住所・電話・営業時間・料金を変えたら、ページ本文・構造化データ・フッターの3か所を直してください。**

講座を増減したら `courses.html` の `ItemList` も揃えてください（時間割の `TIMETABLE`・講座一覧・構造化データで3か所あります）。

### フッター（NAP）

全ページ共通で、フッターに塾名・両校舎の住所・開校時間・電話・メールを出しています（ローカル検索対策）。マークアップは `.footer-nap` ／ `.footer-bottom`、CSS は各ページの `</style>` 直前にまとめてあります。**どれか1ページを直したら、全ページ揃えてください。**

### sitemap.xml / robots.txt

`sitemap.xml` に検索結果へ出すページを列挙し、`robots.txt` からそこを指しています。**ページを追加・削除したら `sitemap.xml` も更新してください**（`lastmod` も直す）。

完了ページと個別案内ページ（`/apply-complete` `/sw-mendan` `/sw-mendan-complete`）は、各ページの `meta robots="noindex"` で除外しています。robots.txt で `Disallow` にすると noindex 自体を読んでもらえなくなるので、そちらには書きません。

`/kokugo` はどこからもリンクしていない運用なので、sitemap にも入れていません。検索から来てほしくなったら sitemap に追加してください。

`apply-complete.html` は検索結果に出す必要がないので `noindex` を付けています。

## 画像

写真は **幅900px / JPEG品質88** に統一しています（表示は最大400px幅なので、高解像度ディスプレイでも十分）。新しい写真を追加するときも同じ条件に落としてから置いてください。

1枚目以外の `<img>` には `loading="lazy" decoding="async"` を付けます。

## アナリティクス

GA4（`G-TLJQ87F61R`）を全ページの `<head>` 内、viewport meta の直後に設置しています。
`intensive-template.html` にも入っているので、雛形からコピーしたページにも自動で付いてきます。

**新しいページを作るときは、このタグを忘れずに入れてください。**

## 広告用LP（`lp/`）

Meta広告の飛ばし先専用のページです。通常のサイトとは別扱いにしています。

- `lp/` フォルダに置き、URLは `/lp/inuyama` のようになります。ほかのページからはリンクしません
- **`noindex, nofollow` を必ず付けます**（検索結果に出さない）。`sitemap.xml` には入れません。フッターのNAPやパンくずの構造化データも不要です
- 画像やリンクは `/photo_xxx.jpg` `/booking` のように**先頭に `/` を付けた絶対パス**で書きます（`lp/` の中から相対パスだと切れるため）
- GA4タグとMetaピクセルは通常ページと同じものを入れます
- ナビは最小限（ロゴと体験予約ボタンだけ）。下部に予約・LINEの固定ボタンがあります
- ボタンには `data-cta="..."` を付けると、クリック時に GA4 の `lp_cta_click` イベント（`cta` `lp` `lp_variant`）が送られます。LINEボタン（`_line` で終わるもの）は Meta の `LineClick` も送ります
- 最初の画面の見出しは、広告に合わせて切り替えます。末尾JSの `COPY` に版を足し、URLに `?v=版名` を付けて広告のリンク先にします（`utm_campaign` に `wakaru` が入っている場合も「わかる/できる」版になります）
- 予約ボタンは `/booking?campus=iwakura`（または `inuyama`）にすると、予約フォームの利用校が選ばれた状態で開きます
- 料金・実績・講師・体験記は通常ページの要約です。**正は `courses.html` `results.html` `instructors.html`** なので、そちらを変えたらLPも揃えてください
