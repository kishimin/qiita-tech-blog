---
title: SudachiPyでユーザー辞書を使ってみた
tags:
  - "SudachiPy"
  - "個人開発"
  - "形態素解析"
private: false
updated_at: ""
id: null
organization_url_name: null
slide: false
ignorePublish: true
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

# はじめに

個人開発しているアプリ「Kotogumo」では、ブログの本文をSudachiPyで形態素解析してワードクラウドを作っています。

日向坂46のファンの呼び名である「おひさま」を1語として集計したいのですが、実際に解析してみると、以下のように分割されました。

```text
00001	surface='お'	part_of_speech=('接頭辞', '*', '*', '*', '*', '*')
00002	surface='ひ'	part_of_speech=('名詞', '普通名詞', '副詞可能', '*', '*', '*')
00003	surface='さま'	part_of_speech=('接尾辞', '名詞的', '一般', '*', '*', '*')
```

これだと、名詞だけを取り出したときに残るのは「ひ」です。そこで、「おひさま」を固有名詞としてユーザー辞書に登録してみました。

今回はSudachiPy 0.7.0とSudachiDict-core 20260723.1を使いました。

# ユーザー辞書を作成する

## 参考にした資料

ユーザー辞書の作成と読み込みには、以下の資料を参考にしました。

**CSVの書き方**

https://github.com/WorksApplications/Sudachi/blob/develop/docs/user_dict_v1.md

https://zenn.dev/sorami/articles/6bdb4bf6c7f207

**辞書のビルド**

https://github.com/WorksApplications/SudachiDict

https://toohsk.hateblo.jp/entry/2019/07/30/114719

https://zenn.dev/hosyan/articles/c54abbb5cac5dd

**辞書の読み込み**

https://github.com/WorksApplications/SudachiPy/blob/develop/sudachipy/resources/sudachi.json

https://github.com/WorksApplications/SudachiPy/blob/develop/docs/tutorial.md

## CSVに単語を登録する

`dict/user_dict.csv` をUTF-8で作成し、ヘッダーを付けずに1行に1語ずつ記述します。

```csv
おひさま,4786,4786,5000,おひさま,名詞,固有名詞,一般,*,*,*,オヒサマ,おひさま,*,*,*,*,*
```

「おひさま」を登録したCSVの各列について、先頭から順に説明します。列番号は公式ドキュメントに合わせて0から始めています。

|列番号|項目|今回の設定|
|---|---|---|
|0|解析用表記|入力テキストと照合する文字列。今回は「おひさま」|
|1、2|左連接ID、右連接ID|前後の単語とのつながりやすさを計算するためのID。今回は左右ともに `4786`|
|3|コスト|単語の分割候補を選ぶときに使う値。小さいほど、登録した語が1語として選ばれやすくなります。今回は `5000`|
|4|見出し表記|解析結果の `surface()` で取得する「おひさま」|
|5〜8|品詞1〜4|`名詞,固有名詞,一般,*`|
|9、10|活用型、活用形|名詞なのでどちらも `*`|
|11|読み|カタカナで「オヒサマ」|
|12|正規化形|表記ゆれをまとめるときに使う表記。今回は「おひさま」|
|13|辞書形情報|辞書形として参照する別の単語を指定しないので `*`|
|14〜17|分割タイプ、A単位分割情報、B単位分割情報、語構成情報|今回はすべて `*`|

「おひさま」はファンの呼び名なので、固有名詞として登録しました。[公式ドキュメントの左連接ID・右連接IDの説明](https://github.com/WorksApplications/Sudachi/blob/develop/docs/user_dict_v1.md#1-left_id-左連接-id)では、固有名詞の登録に推奨されているIDが3つあります。そのうち「名詞,固有名詞,一般」に対応する `4786` を左右両方に指定しました。

[コストの説明](https://github.com/WorksApplications/Sudachi/blob/develop/docs/user_dict_v1.md#3-cost-コスト)では、名詞類を登録するときに `5000` ～ `9000` が推奨されています。今回はその範囲の下限である `5000` を指定しました。

19列目の同義語グループIDは、公式のV1仕様で省略できると明記されているので、今回は18列でユーザー辞書を作成しました。

## CSVから辞書ファイルを作成する

ここで必要になるのが、システム辞書の `system.dic` です。SudachiDict-coreをインストールしている場合は、以下のコードで場所を確認できます。

```python
from pathlib import Path

import sudachidict_core

print(Path(sudachidict_core.__file__).parent / "resources/system.dic")
```

`sudachidict_core.__file__` で読み込んだ `__init__.py` の場所がわかるので、その親ディレクトリから `resources/system.dic` をたどっています。

今回はDockerでアプリを動かしているので、依存関係をインストールした後に以下の処理を追加しました。作業ディレクトリには `dict/user_dict.csv` があり、仮想環境は `.venv` にあります。

```dockerfile
RUN SYSTEM_DIC=$(.venv/bin/python -c "from pathlib import Path; import sudachidict_core; print(Path(sudachidict_core.__file__).parent / 'resources/system.dic')") \
    && .venv/bin/sudachipy ubuild -s "$SYSTEM_DIC" -o dict/user_dict.dic dict/user_dict.csv \
    && test -s dict/user_dict.dic
```

`$(...)` でPythonが出力したシステム辞書のパスを受け取り、`SYSTEM_DIC` に代入しています。

`sudachipy ubuild` は、CSVからユーザー辞書を作成するコマンドです。`-s` でシステム辞書のパスを指定する必要があるため、先ほど取得した `SYSTEM_DIC` を渡しています。`-o` にはユーザー辞書の出力先を指定します。

最後の `test -s dict/user_dict.dic` で、作成した辞書ファイルが存在し、サイズが0バイトより大きいことを確認します。ファイルが作成されなかった場合や中身が空だった場合は、Dockerイメージのビルドがそこで失敗します。

# ユーザー辞書を読み込む

先ほど作成したユーザー辞書をSudachiPyで読み込むために、設定ファイル `sudachi.json` に辞書のパスを指定します。

今回は以下のようにファイルを配置しました。

```text
.
├── sudachi.json
└── dict
    ├── user_dict.csv
    └── user_dict.dic
```

`sudachi.json` の `userDict` に、設定ファイルから見た辞書ファイルの相対パスを指定します。ここで指定するのは先ほどビルドした `.dic` ファイルです。

```json
{
    "userDict": ["dict/user_dict.dic"]
}
```

## Pythonでユーザー辞書を読み込む

Kotogumoでは、ブログの本文からワードクラウド用の単語を取り出す `build_word_cloud_text()` の中で、以下の `create_tokenizer()` を呼び出しています。

```python
from pathlib import Path

from sudachipy import dictionary

SERVICE_DIRECTORY = Path(__file__).resolve().parent


def create_tokenizer():
    config = SERVICE_DIRECTORY / "sudachi.json"
    return dictionary.Dictionary(config_path=str(config)).tokenizer()
```

`config_path` に指定するのは、設定ファイル `sudachi.json` のパスです。SudachiPyはこのファイルの `userDict` を見て、`dict/user_dict.dic` を読み込みます。

`config_path="sudachi.json"` と書くと、Pythonを実行したディレクトリによっては設定ファイルが見つかりません。そこで、`Path(__file__).resolve().parent` で `analyze.py` があるディレクトリを取得し、同じ場所にある `sudachi.json` の絶対パスを `str(config)` で文字列にして渡しています。

## 解析結果を確認する

`create_tokenizer()` で作成したトークナイザーで、もう一度「おひさま」を解析してみました。

```text
00001	surface='おひさま'	part_of_speech=('名詞', '固有名詞', '一般', '*', '*', '*')
```

「お」「ひ」「さま」に分かれていた「おひさま」が、固有名詞1語になりました。

## どの辞書が使われたか確認する

すでに標準辞書でも1語になる単語を登録した場合、分割結果だけではどちらの辞書が使われたのかわかりません。そこで、`dictionary_id()` で単語の出どころも確認してみます。

```python
from analyze import create_tokenizer

tokenizer = create_tokenizer()
for word in tokenizer.tokenize("おひさま"):
    print(word.surface(), word.dictionary_id())
```

```text
おひさま 1
```

システム辞書のIDは `0`、最初のユーザー辞書のIDは `1` です。これで、今回CSVに登録した「おひさま」が使われていることも確認できました。
