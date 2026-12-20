---
title: ATDD × Claude Codeの定期実行で、Issueからマージまで自動化してみた
tags:
  - ClaudeCode
  - ATDD
  - AI駆動開発
  - 個人開発
  - ループエンジニアリング
private: false
updated_at: '2026-12-20T19:20:12+09:00'
id: 0c57cc107f5f684710a9
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## 作ろうと思った経緯

きっかけは、東海オンエアの「日本0円帰宅」という企画です[^1]。日本のどこかに飛ばされ、所持金0円から愛知県まで帰ってこられるかに挑戦します。飛ばす先は7桁の数字をランダムに出して決めていて、そのたびに実在する郵便番号かどうかを検証していました。毎回検証するのはだるそうだな、と思いました。それなら、最初から実在する郵便番号の中からランダムに選べばいいのでは、と思ったのが Zipnami の始まりです。

ただ、このアイデアは数か月放置していました。早く形にしたい気持ちもあって、ちょうど試してみたかった開発手法と組み合わせることにしました。

ひとつは ATDD（受け入れテスト駆動開発）です。デブサミでの大園博昭さんの発表で知りました。発表資料では、ATDD を次のように説明しています（9枚目）[^2]。

> テスト駆動開発(TDD)をシステム全体に拡張した開発手法。実装前にE2E相当のテストを書く

もうひとつは `grill-me` です。フロントエンドカンファレンス福岡 2026 の杜甫々さんの講演で知りました（57〜58ページ）[^3]。AI に質問を繰り返させて、計画や設計の認識をそろえるための Skill です[^4]。

ループは、大園さんの発表資料のうち ATDD のループを参考に、Claude Code に作らせました。それ以外のループの動きは自分で指定し、grill-me で1問ずつ質問させながら詰めました。例えば「判断に詰まったらどうするか」「何をもって完了とするか」です。

## Zipnami とは

日本全国の郵便番号から、ひとつをランダムに選んで表示するアプリです。ボタンを押すと、実在する7桁の郵便番号と、その番号に対応する住所がすべて表示されます。データは、日本郵便の `KEN_ALL.CSV` から作った約12万件の郵便番号です。

出た住所は、Web 版では画面に埋め込んだ Google マップで、アプリ版では Google マップを開いて確認できます。直近20件までの結果は履歴に残ります。Web 版には、郵便番号の歴史や書き方、カスタマバーコード、事業所の個別番号などを解説するページもあります。

| 公開先     | URL・状況                                      |
| ---------- | ---------------------------------------------- |
| Web        | https://zipnami.pages.dev                      |
| Android    | Google Play の内部テスト中                     |
| iPhone     | App Store の審査中                             |
| リポジトリ | https://github.com/kishimin/random-postal-code |

### 技術スタック

Bun のワークスペースで、Web・API・モバイルを1つのリポジトリにまとめています。言語はすべて TypeScript です。

| 区分           | 用途                     | 技術                                                                                               |
| -------------- | ------------------------ | -------------------------------------------------------------------------------------------------- |
| フロントエンド | UI                       | React 19、Vite 7                                                                                   |
|                | ルーティング・データ取得 | TanStack Router、TanStack Query                                                                    |
|                | スタイル                 | Tailwind CSS 4、shadcn/ui（Radix UI）、lucide-react                                                |
|                | 地図                     | Google マップの埋め込み                                                                            |
|                | 広告・アクセス解析       | AdSense、Google Analytics（gtag.js、EEA・英国・スイスは同意モード）                                |
|                | テスト                   | Vitest（ブラウザモード）、Testing Library、Storybook、MSW、Playwright（Chromium・WebKit）、Stryker |
|                | 配置                     | Cloudflare Pages                                                                                   |
| バックエンド   | API                      | Hono 4、Zod 4                                                                                      |
|                | 実行環境                 | Cloudflare Workers（Wrangler）                                                                     |
|                | テスト                   | Vitest（`@cloudflare/vitest-pool-workers`）                                                        |
| モバイル       | フレームワーク           | Expo SDK 58、React Native 0.88、Expo Router                                                        |
|                | 履歴の保存               | AsyncStorage                                                                                       |
|                | 広告                     | AdMob（`react-native-google-mobile-ads`）、App Tracking Transparency                               |
|                | テスト                   | Jest（`jest-expo`）、React Native Testing Library                                                  |
|                | ビルド・提出             | EAS Build、EAS Submit                                                                              |
| 共有           | スキーマと型             | `packages/shared`（Zod）                                                                           |
|                | 郵便番号データ           | `packages/postal-data`（`KEN_ALL.CSV` の取得と正規化）                                             |
| その他         | ランタイム・言語         | Bun 1.3、TypeScript 6                                                                              |
|                | 静的解析・整形           | ESLint、Oxlint、Prettier、markuplint                                                               |
|                | 受け入れテスト           | Bun のテストランナー、Playwright、axe-core                                                         |
|                | CI/CD                    | GitHub Actions（PR・push・夜間・デプロイ・ロールバック）、release-please                           |
|                | お問い合わせ             | Google フォーム、Google Apps Script（Discord へ通知）                                              |
|                | 開発の自動化             | Claude Code（定期タスクでループを起動）、Codex（PR レビュー）、Discord（判断待ちの通知）           |

この記事では、Zipnami の開発に ATDD を取り入れ、Issue の実装からマージまでを定期的に繰り返す仕組みを作った経験を紹介します。ループの仕組みや運用中に詰まったこと、完成後に見えてきた改善点をまとめます。

## ループの仕組み

Addy Osmani 氏によると、ループエンジニアリングは、エージェントに毎回プロンプトを書く代わりに、作業を見つけて渡し、結果を確かめ、記録して次を決める仕組みを設計することです[^5]。Zipnami では、人が見ていなくても開発が進むように、Issue の実装からマージまでを AI に自律的に繰り返させる仕組みを作りました。Claude Code の Skill（[`issue-loop`](https://github.com/kishimin-ai-create/ai-skills-for-codex/tree/main/skills/issue-loop)）に、Issue を1件ずつ「受け入れテスト（以下 AT）を書く → 実装する → レビューする → PR を出す → マージする」まで進める手順を書きました。これを Claude Code デスクトップアプリの定期タスクで5時間ごとに起動し、着手できる Issue が無くなるまで回します。5時間ごとにしたのは、Claude の利用上限が5時間ごとにリセットされるのに合わせたためです。

ループ全体の流れは次のとおりです。

```mermaid
flowchart TD
  S["定期タスクで起動"] --> P["現在地を確認"]
  P --> Q{"残りの Issue は？"}
  Q -->|ない| Z["報告して終了"]
  Q -->|ある| R{"AT を書けるか"}
  R -->|書けない| DEF["質問を残して保留"]
  DEF --> P
  R -->|書ける| X["1件を完遂"]
  X --> W["ADR・記事・日誌"]
  W --> P
```

受け入れ条件が足りず AT を書けない Issue は、推測で埋めずに質問を Issue へ残し、`needs-decision` ラベルを付けて飛ばします。1件をマージしたら、その中で下した判断（採用したレビュー指摘、却下した Codex の指摘とその根拠、選ばなかった代替案など）を ADR（Architecture Decision Record、設計判断の記録）に残し、作業の記事と日誌も書かせています。ADR は、次の Issue で同じ議論をやり直さないためです。記事と日誌は学びと実装の記録をとるためです。

「1件を完遂」の中身は次のとおりです。黄色が Claude Code、青が Codex の担当です。Codex が受け持つのは PR のレビューだけで、それ以外はすべて Claude Code が進めます。

```mermaid
flowchart TD
  A["AT を書いて固定"] --> B["TDD で実装"]
  B --> C{"AT が通ったか"}
  C -->|いいえ| B
  C -->|はい| D["別々にレビュー"]
  D --> E{"直す指摘は？"}
  E -->|ある| F["修正"]
  F --> C
  E -->|ない| V["ローカルで検証"]
  V --> G["PR を作る"]
  G --> CI{"CI が通ったか"}
  CI -->|"落ちた（2回まで）"| G2["修正して push"]
  G2 --> CI
  CI -->|"2回直しても落ちる"| DR["draft で保留"]
  CI -->|通った| H["Codex がレビュー"]
  H --> I["妥当性を判定"]
  I --> J{"直す指摘は？"}
  J -->|"ある（最大2周）"| K["修正して push"]
  K -->|再レビューを依頼| H
  J -->|ない| L["返信してマージ"]
  classDef claude fill:#fff3bf,stroke:#b08800
  classDef codex fill:#d0ebff,stroke:#1c7ed6
  class A,B,C,D,E,F,V,G,CI,G2,DR,I,J,K,L claude
  class H codex
```

AT は、未実装が理由で落ちることを確かめてからコミットして固定します。レビューは、テストとプロダクションコードを別々のエージェントで行います。CI の自動修正は2回までで、超えたら PR を draft にして保留します。Codex とのやり取りも2周までで、残った指摘は返信で扱いを明示します。上限を置くのは、無制限に直し続けると「とにかく Green にする」圧力がかかり、テストを弱める道が開いてしまうからです。

### 受け入れテストを書き換えさせない

ATDD で一番怖いのは、AI が「実装を通すためにテストを弱める」ことです。そこで、コミット済みの AT は書き換えられないようにし、ループの中と CI の二重で確かめています。

ループの中では、実装中のコミットのたびに `acceptance/` に変更が無いかを確かめ、PR を出す前にも、AT を固定したコミットからの差分を見ます。変更が見つかったら、その Issue だけでなくループ全体を止めます。AT が変わっていたら、それ以降の Green はどれも根拠にならないからです。

CI では、PR と main の分岐点からの差分で `acceptance/` を調べます。作業ツリーの差分で見ないのは、書き換えてコミットしてしまえば、作業ツリーの差分は消えてしまうからです。新しい AT の追加は通し、既存の AT が変わっていたら落とします。

書き換えてよいのは、人間が Issue 上で承認したときだけです。この決まりは CLAUDE.md に書いてあり、ループ自身のコメントは承認として扱わないこと、書き換えるのは承認された範囲だけにすること、PR に `atdd-unlock-approved` ラベルを付けて承認コメントへリンクすることを定めています。CI は、このラベルがある PR に限って AT の変更を通し、変更したファイルを一覧にして表示します。ただし、AT の削除やリネーム、シンボリックリンクへの差し替えは、ラベルがあっても CI が落とします。どれも、ファイルが消えたり、実行されなくなったり、中身を別のファイルにすり替えたりして、テストを実質的に無くせてしまうからです。

## 詰まったこと

### 人の承認待ちで止まっていた

ある日、全然進んでいないなと思って Claude Code に尋ねたところ、人の承認が必要なところで停止していたことが分かりました。main へのコミットは、9/28 から 10/16 までの間に1件だけでした。

止まり方は2種類ありました。

- **判断待ち**: ループは判断できないことに当たると、Issue に質問を残して次の Issue へ進みます。ところが、自分がその質問に気づいていませんでした
- **権限の確認待ち**: ループがその場で組み立てたコマンドが権限の確認画面を出し、無人なので誰も押さないまま約8日間止まっていました

どちらも、人が見ていない定期実行だから起きた止まり方です。対話しながら使っていれば、質問にも確認画面にもその場で答えられます。

そこで、判断が必要になったら **Discord へ通知する** ようにしました。ループに Discord の Webhook を叩かせて、決めること、選択肢、推奨、そのまま貼れる返信の例を1通にまとめて送らせています。Discord を読むだけで答えられるようにするためです。権限の確認待ちのほうは、確認画面を出さずに自動で拒否し、別の方法を探させるようにしました。止まるよりは、拒否されて別の方法を探すほうがましだからです。

### 人がやる作業でも止まっていた

Secrets の登録、管理画面での設定、実機での確認のように、**人がやらないといけない作業**もありました。これらは「どれを選ぶか」という判断ではないので通知に乗らず、ループはそこで止まっていました。

そこで、こうした作業も Discord へ送らせるようにしました。自分がやり方を知らない作業もあったので、番号付きの手順と、終わったら何と返信すればよいかまで書かせています。

### 「ローカルで通った」と CI の結果が食い違った

ループは PR の本文に、ローカルで実行した検証コマンドとその結果を書きます。ところが、本文では「Passed」になっているのに、CI ではフォーマットや型チェック、ビルドで落ちる PR がいくつもありました。どれもタイミングに左右されない検査なので、push した内容でローカルで実行していれば、同じように落ちたはずです。

本文を読むと、コミットしていない変更がローカルに残っていたり、一部のパッケージだけ実行していたりしました。検証した内容と、push した内容が違っていたのです。もちろん、API キーの有無や、リポジトリの外にある `node_modules` のように、環境の違いで落ちたものもありました。

無人のループにマージまで任せるなら、AI の報告ではなく、CI の結果をマージの条件にする必要があります。Zipnami では、CI がすべて通った PR だけをマージするようにしています。

## 改善したいこと

アプリは完成しましたが、コードを見返すと、直したいところが2つありました。

### 受け入れテストが多すぎた

執筆時点で、`acceptance/` には AT が66ファイル、20,309行、433ケースあります。アプリ本体のコード（テスト、Storybook、生成物を除いた `.ts` / `.tsx`）は12,508行なので、AT だけで本体の1.6倍あります。

中には、README や CI の YAML の書き方を読んで検査する AT もあり、`.md` や `.yml` を読む AT が20ファイルあります。たとえば、Web 版のリリース前の確認を記録する Issue #21 の AT は、`docs/release-checklist.md` を読んで、確認項目のチェックボックスに印が付いているかを確かめます。

```ts
test("every representative category has at least one check recorded as done", () => {
  const items = checklistItems(readChecklist());

  for (const category of categories) {
    const done = items.some(
      (item) =>
        item.checked &&
        (category.pattern.test(item.text) ||
          item.headings.some((heading) => category.pattern.test(heading))),
    );
    expect({ category: category.name, recordedAsDone: done }).toEqual({
      category: category.name,
      recordedAsDone: true,
    });
  }
});
```

確かめているのは「確認したと Markdown に書いてあるか」です。アプリが正しく動くかではありません。`[ ]` を `[x]` に書き換えれば通ります。

しかも、テストの中に条件分岐があります。`for` でカテゴリを回し、`&&` と `||` を組み合わせて判定しています。テストにロジックがあると、そのテスト自体が正しいかを別に確かめる必要が出てきます。何を確かめているのかも、一目では分かりません。このファイルだけで236行あります。

AT の弱点を補強する Issue（「Strengthen weak spots in the … AT」など）も3件作られていて、AT を固くすること自体が目的になっていた時期がありました。受け入れ条件を AI に書かせると、条件の数だけ AT が増えていきます。

### コメントが長すぎた

執筆時点で、TypeScript のファイル全体（53,214行）のうち、コメントの行が11,353行（21%）ありました。15行以上続くコメントのかたまりが110か所あり、一番長いものは AT の冒頭の121行です。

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

「コメントには Why not を書く」というルールを渡していましたが、AI は理由を丁寧に書きすぎます。ADR や Issue に書いてあることまで、コメントで繰り返していました。

## やってみたいこと

改善したいことの2つは、どちらも AI に任せきりにして量が増えた問題です。ルールで量に上限を設け、lint や CI でも止められるようにしたいです。あわせて、AT が通ったあとの確かめ方も増やしたいです。1つずつ見ていきます。

### AT を絞る

受け入れ条件は AI に書かせきらず、grill-me で人と詰めてから Issue に書きたいです。1つの Issue に付ける受け入れ条件の数にも、上限を設けたいです。

CLAUDE.md には、「AT は利用者から見える振る舞いだけを確かめる。ドキュメントや設定ファイルの中身は AT で検査しない」と書きたいです。

ESLint の `no-conditional-in-test` ルールを使って禁止したいです。

### コメントを短くする

CLAUDE.md に、「コメントは1か所5行まで。ADR や Issue に書いてあることは繰り返さず、リンクする」と書きたいです。レビューの観点にも、長いコメントと、ADR や Issue の繰り返しを加えたいです。

そのうえで、一定の行数を超えて続くコメントを CI で検出したいです。ルールが守られなかったときに、マージの前で止まるようにするためです。

### 検証専用のサブエージェントを足す

今のループでは、実装したエージェントが「テストが通った」と報告し、それを CI で確かめています。ここに、実装に関わっていないサブエージェントを足したいです。受け入れ条件を本当に満たしているかに加えて、コードやテストの質も確かめさせたいです。テストの中に条件分岐がある、Markdown の中身しか見ていない、といった AT も、ここで指摘できるようにしたいです。Osmani 氏も、書いたエージェントとは別の検証役を置くことを勧めています[^5]。

### Playwright で録画して、人が動画を見る

AT が通っても、画面が本当に使える形になっているかは分かりません。チェックボックスに印があるかを確かめるだけの AT のように、テストが的外れなこともあります。そこで、Playwright で操作の様子を動画に残し、人が動画を見て確かめるようにしたいです。

## おわりに

ATDD とループを組み合わせて、Zipnami を完成まで持っていけました。作ってみて大事だと感じたのは、「テストが通った」を AI の報告ではなく、仕組みで確かめることです。AT を固定して書き換えを CI で検査し、CI の結果をマージの条件にしたことで、Green を根拠として扱えるようになりました。次は、上の対策で、AT とコメントを書きすぎないようにしてみたいです。

## 参考

[^1]: [【まさかの東北】第１回！日本０円帰宅！！（東海オンエア）](https://www.youtube.com/watch?v=b7iWY4-5KoQ)

[^2]: [なぜ「テストが通った」はAI時代に信用できなくなったのか 〜受け入れテスト駆動開発(ATDD)にたどり着くまで〜（Developers Summit 2026 FUKUOKA）](https://speakerdeck.com/o3/2026-devsumi-ozono)

[^3]: [杜甫々が語るフロントエンド開発技術の歴史と今後（フロントエンドカンファレンス福岡 2026）](https://www.tohoho-web.com/ot/frontend-conference-tohoho_20260912_1.pdf)

[^4]: [grill-me（mattpocock/skills）](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me)

[^5]: [Loop Engineering（Addy Osmani）](https://addyosmani.com/blog/loop-engineering/)
