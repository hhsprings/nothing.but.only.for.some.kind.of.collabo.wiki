措置が容易と思われるか、もしくはもう「解決してるようなもの」なもの。

## STEP1: まずは conf.py の設定を忘れずに ##

* ERROR(RSC-005):
> Error while parsing file 'character content of element
> "dc:description" invalid; must be a string with length at least 1
> (actual length was 0)'.

* pos: build/epub3/Python.epub/content.opf(8,38), etc:

```html
<?xml version="1.0" encoding="UTF-8"?>
<package xmlns="http://www.idpf.org/2007/opf" version="3.0" xml:lang="en"
      unique-identifier="unknown">
  <metadata xmlns:opf="http://www.idpf.org/2007/opf"
        xmlns:dc="http://purl.org/dc/elements/1.1/">
    <dc:language>en</dc:language>
    <dc:title>Python 3.5.2 documentation</dc:title>
    <dc:description></dc:description> <!-- error pos (8) -->
    <dc:creator>Python Documentation Authors</dc:creator>
    <dc:contributor>unknown</dc:contributor>
    <dc:publisher>Python Software Foundation</dc:publisher>
    <dc:rights>2001-2016, Python Software Foundation</dc:rights>
    <dc:identifier id="unknown">unknown</dc:identifier>
    <dc:date>2016-09-28T02:59:42Z</dc:date>
    <meta property="dcterms:modified">2016-09-28T02:59:42Z</meta>
  </metadata>
  <manifest>
    <item id="ncx" href="toc.ncx" media-type="application/x-dtbncx+xml" />
```

これは CPython Docs の conf.py に epub3_description を埋めるのが正しい? かな。(とはいえ現状 CPython は epub3 を出そうともしてないので、「やるなら忘れずに」てことか。) conf.py に以下を挿入:

```python
epub3_description = 'Python Documentation.'  # just for example...
```

これで再生成すればこのエラーは消える。のでいずれにせよこれはビルダの問題ではない、ということでたぶん良い。

## STEP2: invalid な URI を rst ソースから根絶すべし ##

* ERROR(RSC-005):
> Error while parsing file 'value of attribute "href" is invalid; must
> be a URI'.

* ERROR(RSC-020):
> 'http://schemers.org/Documents/Standards/R5RS/HTML/r5rs-Z-H-9.html#%_s
> ec_6.2' is not a valid URI.

* pos: build/epub3/Python.epub/whatsnew/2.6.xhtml(1328,130), etc:

```html
<a class="reference internal" href="../library/math.xhtml#math.trunc" title="math.trunc"><code class="xref py py-func docutils literal"><span class="pre">math.trunc()</span></code></a> rounds toward zero, returning the closest
<code class="xref py py-class docutils literal"><span class="pre">Integral</span></code> that&#8217;s between the function&#8217;s argument and zero.</p>
<div class="admonition seealso">
<p class="first admonition-title">See also</p>
<dl class="docutils">
<dt><span class="target" id="index-19"></span><a class="pep reference external" href="https://www.python.org/dev/peps/pep-3141"><strong>PEP 3141</strong></a><span class="link-target"> [https://www.python.org/dev/peps/pep-3141]</span> - A Type Hierarchy for Numbers</dt>
<dd>PEP written by Jeffrey Yasskin.</dd>
</dl>
<p><a class="reference external" href="https://www.gnu.org/software/guile/manual/html_node/Numerical-Tower.html#Numerical-Tower">Scheme&#8217;s numerical tower</a><span class="link-target"> [https://www.gnu.org/software/guile/manual/html_node/Numerical-Tower.html#Numerical-Tower]</span>, from the Guile manual.</p>
<p class="last"><a class="reference external" href="http://schemers.org/Documents/Standards/R5RS/HTML/r5rs-Z-H-9.html#%_sec_6.2">Scheme&#8217;s number datatypes</a><span class="link-target"> [http://schemers.org/Documents/Standards/R5RS/HTML/r5rs-Z-H-9.html#%_sec_6.2]</span> from the R5RS Scheme specification.</p> <!-- error pos (1328) -->
</div>
<div class="section" id="the-fractions-module">
<h3>The <a class="reference internal" href="../library/fractions.xhtml#module-fractions" title="fractions: Rational numbers."><code class="xref py py-mod docutils literal"><span class="pre">fractions</span></code></a> Module</h3>
<p>To fill out the hierarchy of numeric types, the <a class="reference internal" href="../library/fractions.xhtml#module-fractions" title="fractions: Rational numbers."><code class="xref py py-mod docutils literal"><span class="pre">fractions</span></code></a>
module provides a rational-number class.  Rational numbers store their
values as a numerator and denominator forming a fraction, and can
exactly represent numbers such as <code class="docutils literal"><span class="pre">2/3</span></code> that floating-point numbers
can only approximate.</p>
<p>The <code class="xref py py-class docutils literal"><span class="pre">Fraction</span></code> constructor takes two <code class="xref py py-class docutils literal"><span class="pre">Integral</span></code> values
that will be the numerator and denominator of the resulting fraction.</p>
```

「%」の問題のようだ。誰が悪い、これ? たとえば 'http://schemers.org/Documents/Standards/R5RS/HTML/r5rs-Z-H-9.html#%25_sec_6.2' で 'http://schemers.org/Documents/Standards/R5RS/HTML/r5rs-Z-H-9.html#%_sec_6.2' に飛べる。ビルダでの措置は可能かもしれないけれど、ドキュメントの記述として「valid な URL を書け!」という話でもあるか? とはいえ執筆者にこれを求めるのは結構キツい気がする。

と思ったが、CPython のドキュメントに限ればこれはどうやら一箇所だけ。CPython のドキュメントとして修正すれば良い、という結論でも良いかもしれない。


## STEP3: Entity 'xxx' not defined 問題 ##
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

***
docutils の trunk に html5 対応が入っていることがわかった。試しに(先の置換をやめつつ) docutils.writers.html5_polyglot に置き換えてみたが、Entity 'xxx' not defined 問題は消えない。公式リリース時には解消するだろうか?

***
**2016-09-29追記:**
Sphinx 1.5a1、渋川さんが提案中の feature/http5 ([PR#2805](https://github.com/sphinx-doc/sphinx/pull/2805)) のどちらでも、この問題は解消しないらしい。html5 はまだドラフトなのでどれが正しいのかまだわからないのだと思うが、epub バリデータもこれの扱いについては揺れているのであろうか?

**2016-09-29 19:20 :**
1.5a1、PR#2805 共通で問題となっているのは「copy」「ndash」「rarr」の3つ。うち、「ndash」は sphinx の theme 内に発見。themes/basic/genindex-single.html 内に
```
{% trans key=key %}Index &ndash; {{ key }}{% endtrans %}
```
が直接埋め込まれている。

**2016-09-29 20:40 :**
copy、rarr の場所も特定。copy は sphinx の locale に埋め込まれている(js と po に):

```
#: sphinx/themes/basic/layout.html:189
#, python-format
msgid "&copy; <a href=\"%(path)s\">Copyright</a> %(copyright)s."
msgstr "&copy; <a href=\"%(path)s\">Copyright</a> %(copyright)s."
```

なお、PO 内には「mdash」も埋め込まれているようだ。

rarr は writers/html.py の中:

```python
    def depart_desc_type(self, node):
        pass

    def visit_desc_returns(self, node):
        self.body.append(' &rarr; ')

    def depart_desc_returns(self, node):
        pass
```


## STEP4: 廃止要素のうち置き換えが容易と思われるもの ##
### &lt;tt&gt; ###
* ERROR(RSC-005):

> Error while parsing file 'element "tt" not allowed here; expected the
> element end-tag, text or element "a", "abbr", "area", "audio", "b",
> "bdi", "bdo", "br", "button", "canvas", "cite", "code", "command",
> "datalist", "del", "dfn", "em", "embed", "i", "iframe", "img",
> "input", "ins", "kbd", "keygen", "label", "link", "map", "mark",
> "meta", "meter", "ns1:switch", "ns2:math", "ns3:svg", "object",
> "output", "progress", "q", "ruby", "s", "samp", "script", "select",
> "small", "span", "strong", "sub", "sup", "textarea", "time", "u",
> "var", "video" or "wbr" (with xmlns:ns1="http://www.idpf.org/2007/ops"
> xmlns:ns2="http://www.w3.org/1998/Math/MathML"
> xmlns:ns3="http://www.w3.org/2000/svg")'.

* pos: build/epub3/Python.epub/download.xhtml(77,19), etc:

```html
  </tr>
 <tr><td>EPUB</td>
    <td><a href="https://docs.python.org/ftp/python/doc/3.5.2/python-3.5.2-docs.epub">Download</a> (ca. 4.5 MB)</td>
    <td></td>
  </tr>
</table>

<p>These archives contain all the content in the documentation.</p>

<p>HTML Help (<tt>.chm</tt>) files are made available in the "Windows" section <!-- error pos (77) -->
on the <a href="https://www.python.org/download/releases/3.5.2/">Python
download page</a>.</p>


<h2>Unpacking</h2>

<p>Unix users should download the .tar.bz2 archives; these are bzipped tar
archives and can be handled in the usual way using tar and the bzip2
program. The <a href="http://www.info-zip.org">InfoZIP</a> unzip program can be
used to handle the ZIP archives if desired. The .tar.bz2 archives provide the
```

tt はいずれにせよ html 4 の世界でも「推奨されない」扱いになりつつあるので、無条件に置き換えて良いのではないか。なお、この「chm」は CPython 独自の template の「Doc/tools/templates/download.html」。この一箇所だけらしい。ので Sphinx での対応は必要ない(Sphinx 自体は tt で何かを書き出そうとはしていない模様)。

[w3schools.com](http://www.w3schools.com/tags/tag_tt.asp)での説明:

> If &lt;tt&gt; was used for marking up keyboard input, consider the &lt;kbd&gt; element; for variables, consider the &lt;var&gt; element; for computer code, consider the &lt;code&gt; element; and for computer output, consider the &lt;samp&gt; element, or use CSS instead.

> CSS syntax: &lt;p style="font-family:'Lucida Console', monospace"&gt;

kbd, var, code, samp に収まらない例はあるはず。なので kbd, var, code, samp に頑張って置き換えることを「せずに」シンプルに style をダイレクトに突っ込むか、class 指定して css にスタイルを追い出すだけ、というアプローチがおそらく一番無難で素直。
