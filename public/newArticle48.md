---
title: Beautiful SoupでHTMLタグを取り除くときにブログの改行を残す
tags:
  - Python
  - BeautifulSoup
  - SudachiPy
  - WordCloud
private: false
updated_at: ""
id: null
organization_url_name: null
slide: false
ignorePublish: true
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## 辞書に登録したのに、ハッシュタグの「#」が消えた

Kotogumoで松尾桜さんのブログからワードクラウドを作ると、`sakulovelog` と表示されていました。SudachiPyのユーザー辞書には `#sakulovelog` と登録しています。どこで `#` が消えたのでしょうか。

[松尾桜さんのブログ「わたしの元気はどこから？？」](https://www.hinatazaka46.com/s/official/diary/detail/72281) を開くと、記事の最後にハートがあり、その下に行を空けてハッシュタグが書かれています。取得した本文の該当箇所を抜き出すと、こうなっていました。

```html
❤︎<br/><br/><br/><br/>#sakulovelog
```

ところが、形態素解析の直前に本文を出力すると、ハートのすぐ隣に `#` がありました。

```python
import re

body = "❤︎<br/><br/><br/><br/>#sakulovelog"
print(re.sub(r"<.*?>", "", body))
# ❤︎#sakulovelog
```

HTMLタグを空文字に置き換えると、改行まで消えてしまいます。Kotogumoの辞書でこの文字列を解析すると、SudachiPyは `❤︎#` と `sakulovelog` に分けました。これでは、後からWordCloudの正規表現でハッシュタグを拾おうとしても、すでに `#` が別の単語にくっついています。

## Beautiful Soupでタグを除き、文字参照を元の文字に戻す

本文にはもう一つ気になる表記がありました。「ミート&グリート」の `&` が `&amp;` として保存されていることがあります。これも辞書に登録した表記と違うので、形態素解析の前に戻したいです。

そこで、HTMLを解析するPythonのライブラリ、Beautiful Soupを使いました。Kotogumoでは次のコマンドで追加しました。

```console
uv add beautifulsoup4
```

```python
from bs4 import BeautifulSoup

body = "<p>ミート<span>&amp;</span>グリート</p>&lt;ライブ&gt;"
soup = BeautifulSoup(body, "html.parser")
print(soup.get_text())
```

```text
ミート&グリート<ライブ>
```

HTMLを読み込むときに、`&amp;` は `&`、`&gt;` は `>`、`&lt;` は `<` に戻ります。`get_text()` でテキストを取り出すと、HTMLタグの `<p>` や `<span>` は消え、文字参照で書かれていた `<ライブ>` は本文として残りました。

以前は本文とタイトルをつなげてから `html.unescape()` を呼んでいました。これを続けると、たとえば本文の `&amp;lt;` がBeautiful Soupで `&lt;` になり、さらに `html.unescape()` で `<` になります。そこで、本文はBeautiful Soupで処理し、プレーンテキストのタイトルだけに `html.unescape()` を使うようにしました。

## soup.text と soup.get_text() のどちらを使うか

ハートの例に戻ります。先ほどの `get_text()` だけで改行は残るのでしょうか。

```python
soup = BeautifulSoup("❤︎<br/><br/><br/><br/>#sakulovelog", "html.parser")
print(repr(soup.text))
print(repr(soup.get_text()))
print(repr(soup.get_text("\n")))
```

```text
'❤︎#sakulovelog'
'❤︎#sakulovelog'
'❤︎\n#sakulovelog'
```

`soup.text` と引数なしの `soup.get_text()` は同じ結果でした。`get_text("\n")` ならハートとタグが離れますが、4つの `<br/>` に対して改行は1つです。指定した区切り文字は、取り出したテキスト同士をつなぐときに使われるためです。

試しに、先ほどの「ミート&グリート」にも同じ区切り文字を指定してみました。

```python
soup = BeautifulSoup("ミート<span>&amp;</span>グリート", "html.parser")
print(repr(soup.get_text("\n")))
# 'ミート\n&\nグリート'
```

今度は、文字の見た目を変えるために `<span>` で囲んだ箇所にも改行が入ってしまいました。

## brタグだけを改行に置き換える

そこで、`find_all("br")` で改行タグを探し、`replace_with("\n")` で1つずつ改行に置き換えてから、区切り文字を指定せずに本文を取り出しました。

```python
from bs4 import BeautifulSoup


def remove_html_tag(text: str) -> str:
    soup = BeautifulSoup(text, "html.parser")
    # get_text() だけではハートとタグがつながり、一律に区切ると span の途中で単語が分かれる。
    for br in soup.find_all("br"):
        br.replace_with("\n")
    return soup.get_text()


print(repr(remove_html_tag("❤︎<br/><br/><br/><br/>#sakulovelog")))
print(repr(remove_html_tag("ミート<span>&amp;</span>グリート")))
```

```text
'❤︎\n\n\n\n#sakulovelog'
'ミート&グリート'
```

## 松尾桜さんのブログをもう一度集計する

松尾さんのブログで、形態素解析前に `#sakulovelog` が登場したのは113回でした。同じユーザー辞書を使い、WordCloudに渡す直前の単語を数え直しました。

| 表記 | 修正前 | 修正後 |
| --- | ---: | ---: |
| `#sakulovelog` | 2回 | 113回 |
| `sakulovelog` | 111回 | 0回 |

修正前に `#` が落ちた111回は、どれもタグを取り除いた後にハートとつながっていた箇所です。修正後はWordCloudの集計でも `#sakulovelog` が113回で86位に入り、上位100語から作った画像にも `#` 付きで表示されました。

## 参考

- [Beautiful Soup公式ドキュメント（目次）](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [インストール方法](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#installing-beautiful-soup)
- [HTMLを読み込む](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#making-the-soup)
- [パーサーの指定](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#specifying-the-parser-to-use)
- [パーサーによる解析結果の違い](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#differences-between-parsers)
- [文字参照の変換](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#entities)
- [find_all() でタグを探す](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#find-all)
- [replace_with() でタグを置き換える](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#replace-with)
- [get_text() で区切り文字を指定する](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#get-text)
- [Python標準ライブラリの html.unescape()](https://docs.python.org/ja/3/library/html.html#html.unescape)
