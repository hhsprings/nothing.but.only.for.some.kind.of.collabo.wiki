* ERROR(RSC-007):

> Referenced resource could not be found in the EPUB.

* pos: build/epub3/Python.epub/index.xhtml(89,65), etc:

```html
  <table class="contentstable" align="center"><tr>
    <td width="50%">
      <p class="biglink"><a class="biglink" href="py-modindex.xhtml">Global Module Index</a><br/>
         <span class="linkdescr">quick access to all modules</span></p>
      <p class="biglink"><a class="biglink" href="genindex.xhtml">General Index</a><br/>
         <span class="linkdescr">all functions, classes, terms</span></p>
      <p class="biglink"><a class="biglink" href="glossary.xhtml">Glossary</a><br/>
         <span class="linkdescr">the most important terms explained</span></p>
    </td><td width="50%">
      <p class="biglink"><a class="biglink" href="search.xhtml">Search page</a><br/> <!-- error pos (89) -->
         <span class="linkdescr">search this documentation</span></p>
      <p class="biglink"><a class="biglink" href="contents.xhtml">Complete Table of Contents</a><br/>
         <span class="linkdescr">lists all sections and subsections</span></p>
    </td></tr>
  </table>

  <p><strong>Meta information:</strong></p>
  <table class="contentstable" align="center"><tr>
    <td width="50%">
      <p class="biglink"><a class="biglink" href="bugs.xhtml">Reporting bugs</a></p>
```

Sphinx か CPython 固有か。docutils ではないような気がする。
***
**2016-09-30追記:**
<s>渋川さんが提案中の [PR#2805](https://github.com/sphinx-doc/sphinx/pull/2805) でこの問題は解消する。</s>
解決しない。

**2016-09-30 14:50**
CPython のテンプレート tools/templates/indexcontent.html が埋め込んでいる:
```html
      <p class="biglink"><a class="biglink" href="{{ pathto("search") }}">{% trans %}Search page{% endtrans %}</a><br/>
         <span class="linkdescr">{% trans %}search this documentation{% endtrans %}</span></p>
```
この search.xhtml は html ビルダでは生成されるが epub ビルダでは生成されない、という問題の模様。

conf.py の書き方も疑われるか?

**2016-09-30 15:05**
epub ビルダは意図して search ページを生成しないようだ:

```python
# The epub publisher

class EpubBuilder(StandaloneHTMLBuilder):
    # ...

    # don't generate search index or include search page
    search = False
```
どうすればいいんだろうかこれは。
