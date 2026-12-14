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

きっかけは、東海オンエアの「日本0円帰宅」という企画[^tokai-onair]です。日本のどこかに飛ばされて、所持金0円から愛知県まで帰ってこられるか、という企画です。この企画では、飛ばす先を決めるために7桁の数字をランダムに出し、それが実在する郵便番号かどうかを検証していました。数字を出すたびに検証するのはだるそうだな、と思いました。それなら、最初から実在する郵便番号をランダムに選べばいいのでは、と思ったのが Zipnami の始まりです。

ちょうど ATDD（受け入れテスト駆動開発）を試してみたいと思っていました。デブサミの登壇資料[^atdd-devsumi]で ATDD を知り、フロントエンドカンファレンス福岡 2026 のとほほさん（杜甫々さん）の講演[^tohoho-fec]で `grill-me`[^grill-me] を知ったので、この2つを使って開発することにしました。`grill-me` は、AI に質問を1つずつ投げさせて、計画や設計の認識をそろえるための Skill です。

アイデア自体は数か月放置していたので、早く形にしたかったという気持ちもありました。

## Zipnami とは

日本全国の郵便番号から、ひとつをランダムに選んで表示するアプリです。

- Web: https://zipnami.pages.dev
- Android: Google Play の内部テスト中
- リポジトリ: https://github.com/kishimin/random-postal-code

この記事では、Zipnami を **ATDD（受け入れテスト駆動開発）**、**ループエンジニアリング**（Claude Code に Issue を1件ずつ完遂させる仕組み）、**定期実行** の3つを組み合わせて作った記録をまとめます。日程やコード量は、2026-11-29 時点の git 履歴と GitHub の Issue から数えた値です。

## 日程

コミットは 2026-09-07 から 2026-11-29 までの約3か月で111件です（squash merge なので、ほぼ PR の数です）。Issue の作成日・クローズ日と合わせて見ると、次のような流れでした。

| 時期 | やったこと |
| --- | --- |
| 9/7〜9/11 | 設計。`docs/design.md`、API とUIの契約を書き、MVP の Issue（#1〜#22）を一括で起票 |
| 9/17〜9/28 | ループで MVP を実装。モノレポの土台、郵便番号データ、Hono の API、React のフロントエンド、履歴、広告、アクセシビリティ、CI |
| 9/29〜10/15 | ほぼ止まっていた期間（後述の「承認待ち」） |
| 10/16〜10/18 | 止まっていた原因を直して再開。弱い受け入れテストの補強、不安定なテストの修正をまとめて処理 |
| 10/27〜11/7 | Google マップ連携、本番デプロイ（Cloudflare Pages / Workers）、Figma のデザイン適用、MVP の通し検証 |
| 11/13 | v1.0.0 の準備（CHANGELOG、リリースノート、セキュリティポリシー） |
| 11/16〜11/20 | Expo でモバイルアプリ（Android / iOS）、AdMob、release-please でのリリース自動化、v1.1.0 |
| 11/24〜11/29 | Android のリリースビルドの不具合修正、AdSense 審査に向けたガイド記事、v1.2.0 |

コミットのある日は37日でした。毎日少しずつ進んだのではなく、ループが回っている時期に一気に進み、止まると何日も進まない、という形です。

## ループ設計

### 受け入れ条件は Issue 本文だけに置く

受け入れ条件の唯一の正は、GitHub Issue 本文の `## Acceptance criteria` です。`docs/ACCEPTANCE.md` のような文書は作りません。同じ条件が Issue と文書の2か所にあると、Issue を閉じる側だけが更新され、文書のほうが古くなるからです。

| 入力 | 場所 |
| --- | --- |
| なぜ作るか | Issue の `## Problem` と `## Proposed solution` |
| 何を満たせば完成か | Issue の `## Acceptance criteria` |
| どこまでやらないか | Issue の `## Out of scope` |

### 1 Issue のサイクル

Claude Code の Skill（`issue-loop`）に、1件の Issue を終えるまでの手順を書きました。

1. 状態を確認する（前回の記憶に頼らず、毎回 GitHub とリポジトリを読み直す）
2. Issue を選び、ブランチを作る
3. 受け入れテスト（AT）を書いて `acceptance/` に置き、失敗することを確かめてコミットする（Outer Red）
4. 内側の TDD を回して実装する
5. テストとコードをレビューする
6. ローカルで検証する（format、lint、型、Small / Medium / Storybook のテスト、カバレッジ、E2E）
7. PR を作り、CI を待つ
8. Codex のレビューを受けて、コメントに返信する
9. squash merge して Issue を閉じる
10. 記事と日誌を書き、次の Issue へ進む

工程ごとにエージェントとモデルを分けています。AT の設計とレビューは間違えると後工程すべてが汚れるので上位モデル（Opus）、ターン数の多い実装や修正は Sonnet です。

### 受け入れテストを書き換えさせない

ATDD で一番怖いのは、AI が「実装を通すためにテストを弱める」ことです。そこで次の決まりを `CLAUDE.md` に書き、CI でも検査しています。

- `acceptance/` 配下の、コミット済みの AT は編集できない
- AT の弱点を直す場合は、Issue 上で人間が承認したときだけ書き換えてよい。PR に `atdd-unlock-approved` ラベルを付ける
- AT の削除とリネームは、承認があっても CI が拒否する

### 判断に詰まったら止まらずに次へ

ループの途中で判断できないことに当たったときは、次の順に処理します。

1. `decision-agent` に、ADR・設計文書・Issue など**書かれている資料だけ**を根拠に答えさせる
2. 先例があれば、先例に従って進み、前提として記録する
3. どこにも書かれていなければ、Issue に質問コメントを残して `needs-decision` ラベルを付け、**次の Issue へ進む**

次回の起動時に、質問への返信を読んで再開します。

## 定期実行設計

Claude Code デスクトップアプリの定期タスク[^scheduled-tasks]（`zipnami-issue-loop`）でループを起動しています。

- 1回の起動で、対象の Issue が尽きるまで続ける
- 最初は毎日1回、現在は `13 */5 * * *`（5時間ごと）
- 起動直後にロックファイルを取り、別の実行が動いていれば何もせず終了する（6時間より古いロックは、止まった実行の残骸として上書き）
- 作業は毎回 `origin/main` から作った git worktree で行い、対話セッションで使っている作業ディレクトリには触らない
- 無人実行では、作業ブランチへの push と、CI が全て成功した PR の squash merge を許可する。`main` への直接 push と force push はしない

最初の設定は2時間ごとでしたが、1回の実行が数時間かかるので、次の起動と前回の実行がぶつかります。実際、同じ作りの別の定期タスクでは、2つの実行が同時に「実行中」のまま残り、片方は活動が止まった「ゾンビ」になりました。重複実行ガードとワークツリーの準備は、その場でコマンドを組み立てさせず、スクリプト（`loop-guard.sh`）にまとめています。

## 使用した技術

| 領域 | 技術 |
| --- | --- |
| モノレポ | Bun workspaces、TypeScript |
| Web フロントエンド | React、Vite、TanStack Router、TanStack Query、Tailwind CSS、shadcn/ui（Radix UI）、Zod |
| API | Hono（Cloudflare Workers） |
| モバイル | Expo（Expo Router）、React Native、EAS Build |
| 広告・計測 | Google AdSense、AdMob（UMP による同意）、Google Analytics |
| ホスティング | Cloudflare Pages、Cloudflare Workers |
| テスト | Vitest、Playwright、Testing Library、Storybook、MSW、axe-core、Stryker（ミューテーションテスト）、Jest（モバイル） |
| 静的解析 | ESLint、oxlint、Prettier、markuplint |
| CI/CD | GitHub Actions（PR・push・nightly・デプロイ・ロールバック）、release-please |
| デザイン | Figma |
| AI | Claude Code（ループ・定期タスク・サブエージェント）、Codex（PR レビュー） |
| 通知 | Discord Webhook |

## 工夫したこと

### 人の承認待ちで止まっていたので、Discord に通知した

ある日、全然進んでいないなと思って Claude Code に尋ねたところ、人の承認が必要なところで停止していたことが分かりました。日程の表で、9月末から10月中旬までコミットがほとんど無い期間です。

止まり方は2種類ありました。

- **判断待ち**: Issue に質問を残して `needs-decision` にしたが、私がその質問に気づいていない
- **権限の確認待ち**: ループがその場で組み立てた Bash コマンドが、権限の確認画面を出した。無人なので誰も押さず、10/16 の実行は約8日間止まり、その間は次の定期実行も始まらなかった

GitHub の通知は使えませんでした。ループも私も同じ GitHub アカウントで書き込むため、GitHub は本人の書き込みを本人へ通知しないからです。

そこで、判断が必要になったら **Discord の Webhook[^discord-webhook] へ通知する** ようにしました。Discord を読むだけで判断できることを目標に、1通に次を書かせています。

1. 見出し（`Zipnami #番号 要約 — 判断待ち`）
2. 決めること（背景も2〜4文で）
3. 選択肢 A / B / C と、それぞれを選んだ結果
4. 推奨とその理由
5. そのまま貼れる返信の例と、返信すると次の定期実行が何をするか
6. 質問コメントの URL

同じ質問を何度も送らないよう、送った質問コメントの ID をトラッキング Issue にマーカーとして残しています。

権限の確認待ちのほうは、確認画面を出さずに自動で拒否するフックを入れ、拒否されたら許可ルールに合う単純なコマンドへ書き直すようにしました。止まるよりは、拒否されて別の方法を探すほうがましだからです。

### 人がやらないといけない作業も Discord に手順付きで送らせた

判断（承認）とは別に、**人がやらないといけない作業**がありました。たとえば次のようなものです。

- Cloudflare や GitHub の Secrets の登録
- AdSense・AdMob・Google Play Console の管理画面での設定
- トークンの作成
- 実機での確認

これらは「どれを選ぶか」という承認ではないので、判断待ちの通知には乗らず、ループはそこで止まっていました。

そこで、こうした作業も見出しを `— あなたの作業待ち（判断は不要）` として Discord へ送るようにしました。さらに、**やり方が分からない作業**もあったので、通知には番号付きの手順、いつやればよいか、終わったら Issue に何と返信すればよいか（例: `確認した`）まで書かせています。作業はチャットを離れたあとにやることが多いので、手順が手元に残る Discord のほうが使いやすかったです。

### CI はちゃんと入れたほうがいい

ローカルで通ったテストが、CI で失敗することがありました。PR 向けの CI（`ci-pull-request.yml`）の直近の実行は、成功159件、失敗24件、キャンセル78件です。失敗の原因になった不安定なテストは、そのたびに Issue にして直しています。

- タイミングに依存したリトライのテスト（#41）
- iPhone（Safari）でだけ落ちるライブリージョンのテスト（#53）
- Coverage ジョブで、テストが同時に走って CPU を取り合う（#125）
- GitHub Actions の `ubuntu-latest` が新しいバージョンに変わって、WebKit のジョブが壊れた（#79）

`main` には Ruleset を設定し、PR 必須・直接 push 禁止・squash merge のみ、必須チェック6つが全て成功しないとマージできないようにしています。無人のループにマージまで任せるなら、「何が Green を保証したか」を CI で示せることが前提になります。CI が無いと、テストを弱めて緑にする経路を塞げません。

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

## 参考文献

[^tokai-onair]: 東海オンエア「【まさかの東北】第１回！日本０円帰宅！！」YouTube, 2024-05-02（公開時のタイトルは「【完全ランダム】日本のどこかから所持金０円スタートで愛知県に帰ってきてもらいます。」）. https://www.youtube.com/watch?v=b7iWY4-5KoQ
[^atdd-devsumi]: 大園博昭「なぜ『テストが通った』はAI時代に信用できなくなったのか 〜受け入れテスト駆動開発(ATDD)にたどり着くまで〜」Developers Summit 2026 FUKUOKA, 2026-09-11. https://speakerdeck.com/o3/2026-devsumi-ozono
[^tohoho-fec]: 杜甫々「杜甫々が語るフロントエンド開発技術の歴史と今後」フロントエンドカンファレンス福岡 2026, 2026-09-12. スライド56〜57で grill-me を紹介. https://www.tohoho-web.com/ot/frontend-conference-tohoho_20260912_1.pdf
[^grill-me]: Matt Pocock, `grill-me`（mattpocock/skills）. https://github.com/mattpocock/skills
[^scheduled-tasks]: Anthropic「Schedule recurring tasks in Claude Code Desktop」Claude Code Docs. https://code.claude.com/docs/ja/desktop-scheduled-tasks
[^discord-webhook]: Discord「Webhook Resource」Discord Developer Documentation. https://docs.discord.com/developers/resources/webhook
