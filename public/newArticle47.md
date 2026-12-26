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
