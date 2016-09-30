* ERROR(RSC-005):

> Error while parsing file 'element "col" not allowed here; expected the
> element end-tag or element "caption", "colgroup", "tbody", "tfoot",
> "thead" or "tr"'.

* pos: build/epub3/Python.epub/distributing/index.xhtml(52,27), etc:

```html
    </div>  

    <div class="document">
      <div class="documentwrapper">
          <div class="body" role="main">
            
  <div class="section" id="distributing-python-modules">
<span id="distributing-index"></span><h1>Distributing Python Modules</h1>
<table class="docutils field-list" frame="void" rules="none">
<col class="field-name" /> <!-- error pos (52) -->
<col class="field-body" />
<tbody valign="top">
<tr class="field-odd field"><th class="field-name">Email:</th><td class="field-body"><a class="reference external" href="mailto:distutils-sig&#37;&#52;&#48;python&#46;org">distutils-sig<span>&#64;</span>python<span>&#46;</span>org</a></td>
</tr>
</tbody>
</table>
<p>As a popular open source development project, Python has an active
supporting community of contributors and users that also make their software
available for other Python developers to use under open source license terms.</p>
<p>This allows Python users to share and collaborate effectively, benefiting
```

docutils の trunk にある html5 対応を試しに入れてみるとこの問題は消える模様。

ただ、そもそも唐突な col が html4 で許されていたのかどうか? DTD 読まないとわからないか…:

```
<!ELEMENT TABLE - -
     (CAPTION?, (COL*|COLGROUP*), THEAD?, TFOOT?, TBODY+)>
```

てことなので、html4 では colgroup に囲まれていなくても良かったということか。
***
**2016-09-30追記:**
渋川さんが提案中の [PR#2805](https://github.com/sphinx-doc/sphinx/pull/2805) でこの問題は解消する。
