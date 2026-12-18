---
title: ZipnamiでATDD✕ループエンジニアリング✕定期実行
tags:
  - ""
private: false
updated_at: ""
id: null
organization_url_name: null
slide: false
ignorePublish: true
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## 作ろうと思った経緯

きっかけは、東海オンエアの「日本0円帰宅」という企画です。日本のどこかに飛ばされて、所持金0円から愛知県まで帰ってこられるか、という企画です。この企画では、飛ばす先を決めるために7桁の数字をランダムに出し、それが実在する郵便番号かどうかを検証していました。数字を出すたびに検証するのはだるそうだな、と思いました。それなら、最初から実在する郵便番号をランダムに選べばいいのでは、と思ったのが Zipnami の始まりです。

出典：[^1]

ちょうど ATDD（受け入れテスト駆動開発）を試してみたいと思っていました。デブサミの登壇資料で ATDD を知り、フロントエンドカンファレンス福岡 2026 のとほほさん（杜甫々さん）の講演で `grill-me` を知ったので、この2つを使って開発することにしました。

デブサミの登壇資料では、ATDD について以下のように説明されています。

> テスト駆動開発(TDD)をシステム全体に拡張した開発手法。実装前にE2E相当のテストを書く

出典：[^2]（9枚目）

`grill-me` は、AI に質問を繰り返させて、計画や設計の認識をそろえるための Skill です。

出典：[^3]（57〜58ページ）、[^4]

アイデア自体は数か月放置していたので、早く形にしたかったという気持ちもありました。

## Zipnami とは

日本全国の郵便番号から、ひとつをランダムに選んで表示するアプリです。

- Web: https://zipnami.pages.dev
- Android: Google Play の内部テスト中
- iPhone: App Store の審査中
- リポジトリ: https://github.com/kishimin/random-postal-code

この記事では、Zipnami を **ATDD**、**ループエンジニアリング**（Claude Code に Issue を1件ずつ完遂させる仕組み）、**定期実行** の3つを組み合わせて作ってみて、うまくいったことと詰まったことをまとめます。

## ループの仕組み

Claude Code の Skill に、Issue を1件ずつ「受け入れテストを書く → 実装する → レビューする → PR を出す → マージする」まで進める手順を書きました。これを Claude Code デスクトップアプリの定期タスクで5時間ごとに起動し、着手できる Issue が無くなるまで回します。

実装のループ（ATDD とコードレビュー）を、Claude と Codex の役割で分けると次のようになります。

```mermaid
flowchart TD
  subgraph claude1["Claude Code：ATDD とレビュー"]
    A["受け入れテストを書く<br>Outer Red"] --> B["TDD で実装する<br>Red → Green → Refactor"]
    B --> C{"受け入れテストが<br>通ったか"}
    C -->|いいえ| B
    C -->|はい| D["テストとコードを<br>レビューする"]
    D --> E{"直す指摘が<br>あるか"}
    E -->|ある| F["修正する"]
    F --> C
  end
  E -->|ない| G["PR を作り、CI を通す"]
  subgraph codex["Codex：PR のレビュー"]
    H["差分をレビューする"]
  end
  G --> H
  subgraph claude2["Claude Code：指摘への対応"]
    I["指摘が妥当か判定する"] --> J{"直す指摘が<br>あるか"}
    J -->|"ある（最大2周）"| K["修正して push し、<br>CI を通す"]
    J -->|ない| L["全コメントに返信し、<br>マージする"]
  end
  H --> I
  K -->|再レビューを依頼| H
```

### 受け入れテストを書き換えさせない

ATDD で一番怖いのは、AI が「実装を通すためにテストを弱める」ことです。そこで、コミット済みの受け入れテストは編集できない決まりにし、CI でも検査しています。書き換えてよいのは、Issue 上で人間が承認したときだけです。

## iPhone アプリは Mac なしで出した

Web 版のあと、Expo で Android と iPhone のアプリも作りました。私は Windows しか持っていないので、iPhone アプリも Windows から出しています。

- **ビルド**: `eas build --platform ios` で、Expo のサーバーでビルドします。署名に使う証明書は、Apple Developer Program のアカウントでサインインすると EAS が作ってくれます
- **提出**: `eas submit --platform ios` で App Store Connect へアップロードします
- **動作確認**: TestFlight で自分の iPhone に入れて確認しました。App Store 用のスクリーンショットも iPhone で撮っています

Mac もシミュレーターも無いので、iPhone に入れて初めて分かる不具合がありました。最初のビルドでは、開始画面の見出しや説明文が iOS 26 の半透明のヘッダーの下に隠れて、読めませんでした。画面を `ScrollView` にして `contentInsetAdjustmentBehavior="automatic"` を付けたら、ヘッダーの下から表示されるようになりました。

この修正には単体テストを書いていません。プロパティの値を読み返すテストを書いても、iOS が文字をどこに描くかは確かめられないからです。代わりに、iPhone での確認を根拠にしました。

### App Store に出すまで

- 配信は日本だけにしました。EU で配信すると、DSA（デジタルサービス法）にもとづく事業者情報の申告が必要になるためです
- iPad には対応しないことにしました。対応すると、iPad 用のスクリーンショットも求められるためです
- 広告に AdMob を使っているので、App のプライバシーには AdMob が集めるデータを7種類申告しました
- App Store Connect の掲載情報は Claude に入力させ、私は連絡先とスクリーンショットを入れて審査に出しました

1回目の審査では、Guideline 2.1（Information Needed）で追加の情報を求められました。却下ではなく、「iPhone で起動から撮った画面収録」「アプリの目的」「使っている外部サービス」などを、審査用のメモに書いてほしいという依頼です。

その対応中に、審査に出していたビルドが古い API の URL を向いていて、その API がもう応答しないことに気づきました。新しいビルドに差し替えて、画面収録とメモを付けて再提出し、いまは審査の結果を待っています。

## 詰まったこと

### 人の承認待ちで止まっていた

ある日、全然進んでいないなと思って Claude Code に尋ねたところ、人の承認が必要なところで停止していたことが分かりました。9月末から10月中旬まで、ほとんど進んでいませんでした。

止まり方は2種類ありました。

- **判断待ち**: ループは判断できないことに当たると、Issue に質問を残して次の Issue へ進みます。ところが、私がその質問に気づいていませんでした
- **権限の確認待ち**: ループがその場で組み立てたコマンドが権限の確認画面を出し、無人なので誰も押さないまま約8日間止まっていました

GitHub の通知は使えませんでした。ループも私も同じ GitHub アカウントで書き込むため、本人の書き込みは本人へ通知されないからです。

そこで、判断が必要になったら **Discord へ通知する** ようにしました。Discord を読むだけで答えられるように、決めること、選択肢、推奨、そのまま貼れる返信の例を1通にまとめさせています。権限の確認待ちのほうは、確認画面を出さずに自動で拒否し、別の方法を探させるようにしました。止まるよりは、拒否されて別の方法を探すほうがましだからです。

### 人がやる作業も、手順付きで送らせた

Secrets の登録、管理画面での設定、実機での確認のように、**人がやらないといけない作業**もありました。これらは「どれを選ぶか」という判断ではないので通知に乗らず、ループはそこで止まっていました。

こうした作業も Discord へ送るようにし、やり方が分からないものもあったので、番号付きの手順と、終わったら何と返信すればよいかまで書かせています。

### CI はちゃんと入れたほうがいい

ローカルで通ったテストが CI で落ちることが何度もありました。タイミングに依存するテストや、iPhone の Safari でだけ落ちるテストなどです。

無人のループにマージまで任せるなら、「何が Green を保証したか」を CI で示せることが前提になります。CI が無いと、テストを弱めて緑にする経路を塞げません。

## 振り返り: コードをちらっと見て気になったこと

### 受け入れテストを無駄に書いている

`acceptance/` には AT が66ファイル、20,309行、433ケースあります。アプリ本体のコード（テストと Storybook と生成物を除く `.ts` / `.tsx`）は12,508行なので、AT だけで本体の1.6倍あります。

中には、README や CI の YAML の書き方を読んで検査する AT もあり、`.md` や `.yml` を読む AT が20ファイルあります。AT の弱点を補強する Issue（「Strengthen weak spots in the … AT」など）も何件も作られていて、AT を固くすること自体が目的になっていた時期がありました。受け入れ条件を AI に書かせると、条件の数だけ AT が増えるので、条件を書く段階で絞る必要があったと思います。

### 冗長なコメント、長いコメントが多い

TypeScript のファイル全体（53,214行）のうち、コメントの行が11,353行（21%）ありました。15行以上続くコメントのかたまりが110か所あり、一番長いものは AT の冒頭の121行です。

```ts
/*
 * Acceptance test for Issue #11: Enforce the Web API CORS and secret
 * boundaries.
 *
 * Each test name states the acceptance criterion it holds, so a failure names
 * the criterion that broke rather than only the assertion.
 *
 * Why this acceptance test has no browser
 * ---------------------------------------
 * What this Issue delivers is a rule about which browsers a separately
 * deployed API answers. ...
```

「コメントは Why not を書く」というルールを渡していましたが、AI は理由を丁寧に書きすぎます。ADR や Issue に書いてあることまでコメントで繰り返しているので、コメントの長さに上限を設けるか、レビューで指摘させる必要がありそうです。

## 参考

[^1]: [【まさかの東北】第１回！日本０円帰宅！！（東海オンエア）](https://www.youtube.com/watch?v=b7iWY4-5KoQ)

[^2]: [なぜ「テストが通った」はAI時代に信用できなくなったのか 〜受け入れテスト駆動開発(ATDD)にたどり着くまで〜（Developers Summit 2026 FUKUOKA）](https://speakerdeck.com/o3/2026-devsumi-ozono)

[^3]: [杜甫々が語るフロントエンド開発技術の歴史と今後（フロントエンドカンファレンス福岡 2026）](https://www.tohoho-web.com/ot/frontend-conference-tohoho_20260912_1.pdf)

[^4]: [grill-me（mattpocock/skills）](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me)

