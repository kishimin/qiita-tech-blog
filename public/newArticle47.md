---
title: newArticle47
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

# new article body

文字参照

Kotogumoの開発で

&gt;

&lt;

&amp;

が対象

使用されて大きく表示されていた

画像あり(temp)、gt、lt

ampはちょかひなのんで

https://docs.python.org/ja/3/library/html.html#html.unescape

## アルファベット1文字をワードクラウドから除外する

`html.unescape()` で `&gt;` を `>` に戻すと、文字参照の一部だった `gt` が単語として集計されなくなります。

では、アルファベット1文字だけの単語も除外したい場合はどうすればよいでしょうか。

たとえば「A型」の「A」を形態素解析前に削除すると、「型」だけが残ってしまいます。そこで、SudachiPyで文章を単語に分けた後、単語の表記全体を見て除外するかどうかを決めました。

もともとひらがな1文字を除外していたので、同じ正規表現に半角・全角の英字の大文字と小文字を追加しました。

```python
import re

EXCLUDED_SINGLE_CHARACTER = re.compile(r"[\u3040-\u309fA-Za-zＡ-Ｚａ-ｚ]")
```

品詞で絞り込んだ単語を `word_cloud_terms` に入れ、WordCloudに渡す直前に `fullmatch()` で判定します。

```python
word_cloud_text = " ".join(
    term
    for term in word_cloud_terms
    if not EXCLUDED_SINGLE_CHARACTER.fullmatch(term)
)
```

文字クラス `[...]` は1文字にマッチします。`fullmatch()` は単語全体がパターンに一致するかを調べるので、`A` は除外されますが、`AI` や `A型` がそれぞれ1語として渡された場合はそのまま残ります。

実際に、次の文章をKotogumoのユーザー辞書を使って解析してみました。

```text
A z Ａ ｚ AI 46 空 ひなた坂46
```

WordCloudに渡す直前の文字列は、次のようになりました。

```text
AI 46 空 ひなた坂46
```

漢字1文字の「空」も残っています。

## 形態素解析で1語なのに、なぜ「グリート」だけが表示されるのか

ワードクラウドに「グリート」だけが表示されていたので、まず「ミート&グリート」がSudachiPyでどう分割されたかを確認しました。ところが、WordCloudに渡す直前まで「ミート&グリート」のままでした。

そこで、WordCloudが単語の出現回数を数えるところまで確認してみました。

```python
from wordcloud import WordCloud

text = "ミート&グリート オンラインミート＆グリート #テスト〜投稿"
pattern = r"#[\w〜]+|\w[\w']*"
cloud = WordCloud(regexp=pattern, collocations=False)
print(cloud.process_text(text))
```

```text
{'ミート': 1, 'グリート': 2, 'オンラインミート': 1, '#テスト〜投稿': 1}
```

WordCloudは、スペースで区切って渡した文字列から、`regexp` に指定した正規表現でもう一度単語を取り出します。半角の `&` も全角の `＆` も `\w` に含まれないので、2つの表記から取り出された「グリート」が合計2回と数えられていました。

一方、`#テスト〜投稿` は1語のままです。`|` の左側にある `#[\w〜]+` が、先頭の `#` とそれに続く文字をまとめて拾うためです。

そこで、右側のパターンに、単語の途中にある `&` と `＆` を残す条件を加えました。

```python
pattern = r"#[\w〜]+|\w[\w']*(?:[&＆]\w[\w']*)*"
cloud = WordCloud(regexp=pattern, collocations=False)
print(cloud.process_text(text))
```

```text
{'ミート&グリート': 1, 'オンラインミート＆グリート': 1, '#テスト〜投稿': 1}
```

`[&＆]` の直後にも `\w` が必要なので、単独の `&` や `＆` は集計されません。半角と全角の表記はそのまま残るので、「ミート&グリート」と「ミート＆グリート」は別々に集計されます。

実際に2人分のブログを調べると、「オンライン」「リアル」が付くものを含めて116回登場しました。修正後は116回ともイベント名が1語として集計され、「グリート」だけの出現回数は0回でした。
