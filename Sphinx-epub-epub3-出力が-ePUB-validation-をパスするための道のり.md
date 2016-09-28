たぶん長い道のり。(このページを偶然引き当ててしまった方へ注意。まだ書き始めたばかり、です。1% も書けてない、まだ。)

# 動機と現状 #

Sphinx が生成する ePub を扱えるビューワを増やしたい。あわよくば、Google Play Books など「need to pass the strict ePub validation requirements」なビューワが扱えるようにしたい。

CPython 3.5.2 公式ドキュメント(原文)に対して epub3 ビルダで生成した ePub:

* Google Play Books では読めない。
* Chrome 拡張の Readium では「読める」が以下のエラーが毎ページに出力される:

    This page contains the following errors:

    error on line 566 at column 11: Entity 'copy' not defined

    Below is a rendering of the page up to the first error.

* Chrome 拡張の EMS Epub Reader では読めていない(エラーとは言われていないようだが真っ白ページ)
*  [IDPF の epubcheck](https://github.com/IDPF/epubcheck/releases) にかけると、11743 件のエラー。

# 「Entity 'xxx' not defined」以外の全エラー #
「Entity 'xxx' not defined」は自明なので省略。


# STEP1: Entity 'xxx' not defined 問題 #
ひとまずこの問題の解決だけはすぐに出来そう。

html5 で許される実体参照は "amp", "lt", "gt", "quot", "apos" のみ、とのことで、これら以外の html 4.01 とかで定義されていたものは「そのままリテラルで」もしくは数値参照にすべし、ということらしい。このため、「実体参照に変換する」処理を避けるか、もしくは「逆変換」すれば良い、となる。逆変換のアプローチであればたとえば:

```python
import re
from htmlentitydefs import name2codepoint
_name2codepoint4html5rgx = re.compile(r"&({});".format("|".join(
    (n for n in name2codepoint if n not in ("amp", "lt", "gt", "quot", "apos")))))

def _unescape_for_html5(s):
    def _sub(m):
        n = m.group(1)
        #return chr(name2codepoint[n])
        return "&#{};".format(name2codepoint[n])
    return _name2codepoint4html5rgx.sub(_sub, s)
```

これを使って sphinx/builders/html.py の handle_page 内で逆変換を仮で入れて出力してみた。Readium はどうやらこの問題だけを致命傷扱いしていたらしく、この改造一つだけで「問題なく読めているようにみえる」ようになった。(EMS Epub Reader の状況はまったく変わらず。)

epub、epub3 ビルダだけの問題とは言えず、もはや html5 ビルダを考えなければならないのであろう、という将来像はひとまず置いておくにしても、この変換をどこに入れるのが良い? というのと、そもそもは逆変換するのではなく「"amp", "lt", "gt", "quot", "apos" 以外は変換しない」が正解なのだがどこでやっているのかまだ見つけれてない。

