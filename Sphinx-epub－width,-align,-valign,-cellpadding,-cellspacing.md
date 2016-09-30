いずれも html5 では使えなくなったので css に追い出せ、というだけの対応だが、無論「結構大変」。特に table 周りは昔からクロスブラウザ問題が多いので。

docutils の trunk に html5 対応があり、これを試しに入れてみるとこの問題の一部は消えるが、消えないものもある。消えないものの方がやや多いか。

* ERROR(RSC-005):

> Error while parsing file 'attribute "align" not allowed here; expected
> attribute "about", "accesskey", "aria-activedescendant", "aria-
> atomic", "aria-autocomplete", "aria-busy", "aria-checked", "aria-
> controls", "aria-describedat", "aria-describedby", "aria-disabled",
> "aria-dropeffect", "aria-expanded", "aria-flowto", "aria-grabbed",
> "aria-haspopup", "aria-hidden", "aria-invalid", "aria-label", "aria-
> labelledby", "aria-level", "aria-live", "aria-multiline", "aria-
> multiselectable", "aria-orientation", "aria-owns", "aria-posinset",
> "aria-pressed", "aria-readonly", "aria-relevant", "aria-required",
> "aria-selected", "aria-setsize", "aria-sort", "aria-valuemax", "aria-
> valuemin", "aria-valuenow", "aria-valuetext", "border", "content",
> "contenteditable", "contextmenu", "datatype", "dir", "draggable",
> "dropzone", "hidden", "id", "inlist", "itemid", "itemprop", "itemref",
> "itemscope", "itemtype", "lang", "ns1:type", "ns2:alphabet", "ns2:ph",
> "onabort", "onblur", "oncanplay", "oncanplaythrough", "onchange",
> "onclick", "oncontextmenu", "ondblclick", "ondrag", "ondragend",
> "ondragenter", "ondragleave", "ondragover", "ondragstart", "ondrop",
> "ondurationchange", "onemptied", "onended", "onerror", "onfocus",
> "oninput", "oninvalid", "onkeydown", "onkeypress", "onkeyup",
> "onload", "onloadeddata", "onloadedmetadata", "onloadstart",
> "onmousedown", "onmousemove", "onmouseout", "onmouseover",
> "onmouseup", "onmousewheel", "onpause", "onplay", "onplaying",
> "onprogress", "onratechange", "onreadystatechange", "onreset",
> "onscroll", "onseeked", "onseeking", "onselect", "onshow",
> "onstalled", "onsubmit", "onsuspend", "ontimeupdate",
> "onvolumechange", "onwaiting", "prefix", "property", "rel",
> "resource", "rev", "role", "spellcheck", "style", "tabindex", "title",
> "typeof", "vocab", "xml:base", "xml:lang" or "xml:space" (with
> xmlns:ns1="http://www.idpf.org/2007/ops"
> xmlns:ns2="http://www.w3.org/2001/10/synthesis")'.

* pos: build/epub3/Python.epub/index.xhtml(51,47), etc:

```html
            
  <h1>Python 3.5.2 documentation</h1>
  <p>
    Welcome! This is
    the documentation for Python
    3.5.2, last updated Sep 28, 2016.
  </p>
  
  <p><strong>Parts of the documentation:</strong></p>
  <table class="contentstable" align="center"><tr> <!-- error pos (51) -->
    <td width="50%">
      <p class="biglink"><a class="biglink" href="whatsnew/3.5.xhtml">What's new in Python 3.5?</a><br/>
        <span class="linkdescr"> or <a href="whatsnew/index.xhtml">all "What's new" documents</a> since 2.0</span></p>
      <p class="biglink"><a class="biglink" href="tutorial/index.xhtml">Tutorial</a><br/>
         <span class="linkdescr">start here</span></p>
      <p class="biglink"><a class="biglink" href="library/index.xhtml">Library Reference</a><br/>
         <span class="linkdescr">keep this under your pillow</span></p>
      <p class="biglink"><a class="biglink" href="reference/index.xhtml">Language Reference</a><br/>
         <span class="linkdescr">describes syntax and language elements</span></p>
      <p class="biglink"><a class="biglink" href="using/index.xhtml">Python Setup and Usage</a><br/>
```

* ERROR(RSC-005):

> Error while parsing file 'attribute "cellpadding" not allowed here;
> expected attribute "about", "accesskey", "aria-activedescendant",
> "aria-atomic", "aria-autocomplete", "aria-busy", "aria-checked",
> "aria-controls", "aria-describedat", "aria-describedby", "aria-
> disabled", "aria-dropeffect", "aria-expanded", "aria-flowto", "aria-
> grabbed", "aria-haspopup", "aria-hidden", "aria-invalid", "aria-
> label", "aria-labelledby", "aria-level", "aria-live", "aria-
> multiline", "aria-multiselectable", "aria-orientation", "aria-owns",
> "aria-posinset", "aria-pressed", "aria-readonly", "aria-relevant",
> "aria-required", "aria-selected", "aria-setsize", "aria-sort", "aria-
> valuemax", "aria-valuemin", "aria-valuenow", "aria-valuetext",
> "border", "content", "contenteditable", "contextmenu", "datatype",
> "dir", "draggable", "dropzone", "hidden", "id", "inlist", "itemid",
> "itemprop", "itemref", "itemscope", "itemtype", "lang", "ns1:type",
> "ns2:alphabet", "ns2:ph", "onabort", "onblur", "oncanplay",
> "oncanplaythrough", "onchange", "onclick", "oncontextmenu",
> "ondblclick", "ondrag", "ondragend", "ondragenter", "ondragleave",
> "ondragover", "ondragstart", "ondrop", "ondurationchange",
> "onemptied", "onended", "onerror", "onfocus", "oninput", "oninvalid",
> "onkeydown", "onkeypress", "onkeyup", "onload", "onloadeddata",
> "onloadedmetadata", "onloadstart", "onmousedown", "onmousemove",
> "onmouseout", "onmouseover", "onmouseup", "onmousewheel", "onpause",
> "onplay", "onplaying", "onprogress", "onratechange",
> "onreadystatechange", "onreset", "onscroll", "onseeked", "onseeking",
> "onselect", "onshow", "onstalled", "onsubmit", "onsuspend",
> "ontimeupdate", "onvolumechange", "onwaiting", "prefix", "property",
> "rel", "resource", "rev", "role", "spellcheck", "style", "tabindex",
> "title", "typeof", "vocab", "xml:base", "xml:lang" or "xml:space"
> (with xmlns:ns1="http://www.idpf.org/2007/ops"
> xmlns:ns2="http://www.w3.org/2001/10/synthesis")'.

* pos: build/epub3/Python.epub/py-modindex.xhtml(78,76), etc:

```html
   <a href="#cap-s"><strong>s</strong></a> | 
   <a href="#cap-t"><strong>t</strong></a> | 
   <a href="#cap-u"><strong>u</strong></a> | 
   <a href="#cap-v"><strong>v</strong></a> | 
   <a href="#cap-w"><strong>w</strong></a> | 
   <a href="#cap-x"><strong>x</strong></a> | 
   <a href="#cap-z"><strong>z</strong></a>
   </div>

   <table class="indextable modindextable" cellspacing="0" cellpadding="2"> <!-- error pos (78) -->
     <tr class="pcap"><td></td><td>&#160;</td><td></td></tr>
     <tr class="cap" id="cap-_"><td></td><td>
       <strong>_</strong></td><td></td></tr>
     <tr>
       <td></td>
       <td>
       <a href="library/__future__.xhtml#module-__future__"><code class="xref">__future__</code></a></td><td>
       <em>Future statement definitions</em></td></tr>
     <tr>
       <td></td>
```

* ERROR(RSC-005):

> Error while parsing file 'attribute "cellspacing" not allowed here;
> expected attribute "about", "accesskey", "aria-activedescendant",
> "aria-atomic", "aria-autocomplete", "aria-busy", "aria-checked",
> "aria-controls", "aria-describedat", "aria-describedby", "aria-
> disabled", "aria-dropeffect", "aria-expanded", "aria-flowto", "aria-
> grabbed", "aria-haspopup", "aria-hidden", "aria-invalid", "aria-
> label", "aria-labelledby", "aria-level", "aria-live", "aria-
> multiline", "aria-multiselectable", "aria-orientation", "aria-owns",
> "aria-posinset", "aria-pressed", "aria-readonly", "aria-relevant",
> "aria-required", "aria-selected", "aria-setsize", "aria-sort", "aria-
> valuemax", "aria-valuemin", "aria-valuenow", "aria-valuetext",
> "border", "content", "contenteditable", "contextmenu", "datatype",
> "dir", "draggable", "dropzone", "hidden", "id", "inlist", "itemid",
> "itemprop", "itemref", "itemscope", "itemtype", "lang", "ns1:type",
> "ns2:alphabet", "ns2:ph", "onabort", "onblur", "oncanplay",
> "oncanplaythrough", "onchange", "onclick", "oncontextmenu",
> "ondblclick", "ondrag", "ondragend", "ondragenter", "ondragleave",
> "ondragover", "ondragstart", "ondrop", "ondurationchange",
> "onemptied", "onended", "onerror", "onfocus", "oninput", "oninvalid",
> "onkeydown", "onkeypress", "onkeyup", "onload", "onloadeddata",
> "onloadedmetadata", "onloadstart", "onmousedown", "onmousemove",
> "onmouseout", "onmouseover", "onmouseup", "onmousewheel", "onpause",
> "onplay", "onplaying", "onprogress", "onratechange",
> "onreadystatechange", "onreset", "onscroll", "onseeked", "onseeking",
> "onselect", "onshow", "onstalled", "onsubmit", "onsuspend",
> "ontimeupdate", "onvolumechange", "onwaiting", "prefix", "property",
> "rel", "resource", "rev", "role", "spellcheck", "style", "tabindex",
> "title", "typeof", "vocab", "xml:base", "xml:lang" or "xml:space"
> (with xmlns:ns1="http://www.idpf.org/2007/ops"
> xmlns:ns2="http://www.w3.org/2001/10/synthesis")'.

* pos: build/epub3/Python.epub/py-modindex.xhtml(78,76), etc:

```html
   <a href="#cap-s"><strong>s</strong></a> | 
   <a href="#cap-t"><strong>t</strong></a> | 
   <a href="#cap-u"><strong>u</strong></a> | 
   <a href="#cap-v"><strong>v</strong></a> | 
   <a href="#cap-w"><strong>w</strong></a> | 
   <a href="#cap-x"><strong>x</strong></a> | 
   <a href="#cap-z"><strong>z</strong></a>
   </div>

   <table class="indextable modindextable" cellspacing="0" cellpadding="2"> <!-- error pos (78) -->
     <tr class="pcap"><td></td><td>&#160;</td><td></td></tr>
     <tr class="cap" id="cap-_"><td></td><td>
       <strong>_</strong></td><td></td></tr>
     <tr>
       <td></td>
       <td>
       <a href="library/__future__.xhtml#module-__future__"><code class="xref">__future__</code></a></td><td>
       <em>Future statement definitions</em></td></tr>
     <tr>
       <td></td>
```

* ERROR(RSC-005):

> Error while parsing file 'attribute "valign" not allowed here;
> expected attribute "about", "accesskey", "aria-activedescendant",
> "aria-atomic", "aria-autocomplete", "aria-busy", "aria-checked",
> "aria-controls", "aria-describedat", "aria-describedby", "aria-
> disabled", "aria-dropeffect", "aria-expanded", "aria-flowto", "aria-
> grabbed", "aria-haspopup", "aria-hidden", "aria-invalid", "aria-
> label", "aria-labelledby", "aria-level", "aria-live", "aria-
> multiline", "aria-multiselectable", "aria-orientation", "aria-owns",
> "aria-posinset", "aria-pressed", "aria-readonly", "aria-relevant",
> "aria-required", "aria-selected", "aria-setsize", "aria-sort", "aria-
> valuemax", "aria-valuemin", "aria-valuenow", "aria-valuetext",
> "class", "colspan", "content", "contenteditable", "contextmenu",
> "datatype", "dir", "draggable", "dropzone", "headers", "hidden", "id",
> "inlist", "itemid", "itemprop", "itemref", "itemscope", "itemtype",
> "lang", "ns1:type", "ns2:alphabet", "ns2:ph", "onabort", "onblur",
> "oncanplay", "oncanplaythrough", "onchange", "onclick",
> "oncontextmenu", "ondblclick", "ondrag", "ondragend", "ondragenter",
> "ondragleave", "ondragover", "ondragstart", "ondrop",
> "ondurationchange", "onemptied", "onended", "onerror", "onfocus",
> "oninput", "oninvalid", "onkeydown", "onkeypress", "onkeyup",
> "onload", "onloadeddata", "onloadedmetadata", "onloadstart",
> "onmousedown", "onmousemove", "onmouseout", "onmouseover",
> "onmouseup", "onmousewheel", "onpause", "onplay", "onplaying",
> "onprogress", "onratechange", "onreadystatechange", "onreset",
> "onscroll", "onseeked", "onseeking", "onselect", "onshow",
> "onstalled", "onsubmit", "onsuspend", "ontimeupdate",
> "onvolumechange", "onwaiting", "prefix", "property", "rel",
> "resource", "rev", "role", "rowspan", "spellcheck", "tabindex",
> "title", "typeof", "vocab", "xml:base", "xml:lang" or "xml:space"
> (with xmlns:ns1="http://www.idpf.org/2007/ops"
> xmlns:ns2="http://www.w3.org/2001/10/synthesis")'.

* pos: build/epub3/Python.epub/genindex-A.xhtml(48,39), etc:

```html

    <div class="document">
      <div class="documentwrapper">
          <div class="body" role="main">
            

<h1 id="index">Index &#8211; A</h1>

<table style="width: 100%" class="indextable"><tr>
  <td style="width: 33%" valign="top"><dl> <!-- error pos (48) -->
      
  <dt><a href="library/re.xhtml#re.A">A (in module re)</a>
  </dt>

      
  <dt><a href="library/aifc.xhtml#index-1">A-LAW</a>, <a href="library/sndhdr.xhtml#index-0">[1]</a>
  </dt>

      
  <dt><a href="library/audioop.xhtml#index-0">a-LAW</a>
```

* ERROR(RSC-005):

> Error while parsing file 'attribute "valign" not allowed here;
> expected attribute "about", "accesskey", "aria-activedescendant",
> "aria-atomic", "aria-autocomplete", "aria-busy", "aria-checked",
> "aria-controls", "aria-describedat", "aria-describedby", "aria-
> disabled", "aria-dropeffect", "aria-expanded", "aria-flowto", "aria-
> grabbed", "aria-haspopup", "aria-hidden", "aria-invalid", "aria-
> label", "aria-labelledby", "aria-level", "aria-live", "aria-
> multiline", "aria-multiselectable", "aria-orientation", "aria-owns",
> "aria-posinset", "aria-pressed", "aria-readonly", "aria-relevant",
> "aria-required", "aria-selected", "aria-setsize", "aria-sort", "aria-
> valuemax", "aria-valuemin", "aria-valuenow", "aria-valuetext",
> "class", "content", "contenteditable", "contextmenu", "datatype",
> "dir", "draggable", "dropzone", "hidden", "id", "inlist", "itemid",
> "itemprop", "itemref", "itemscope", "itemtype", "lang", "ns1:type",
> "ns2:alphabet", "ns2:ph", "onabort", "onblur", "oncanplay",
> "oncanplaythrough", "onchange", "onclick", "oncontextmenu",
> "ondblclick", "ondrag", "ondragend", "ondragenter", "ondragleave",
> "ondragover", "ondragstart", "ondrop", "ondurationchange",
> "onemptied", "onended", "onerror", "onfocus", "oninput", "oninvalid",
> "onkeydown", "onkeypress", "onkeyup", "onload", "onloadeddata",
> "onloadedmetadata", "onloadstart", "onmousedown", "onmousemove",
> "onmouseout", "onmouseover", "onmouseup", "onmousewheel", "onpause",
> "onplay", "onplaying", "onprogress", "onratechange",
> "onreadystatechange", "onreset", "onscroll", "onseeked", "onseeking",
> "onselect", "onshow", "onstalled", "onsubmit", "onsuspend",
> "ontimeupdate", "onvolumechange", "onwaiting", "prefix", "property",
> "rel", "resource", "rev", "role", "spellcheck", "style", "tabindex",
> "title", "typeof", "vocab", "xml:base", "xml:lang" or "xml:space"
> (with xmlns:ns1="http://www.idpf.org/2007/ops"
> xmlns:ns2="http://www.w3.org/2001/10/synthesis")'.

* pos: build/epub3/Python.epub/license.xhtml(78,24), etc:

```html
been GPL-compatible; the table below summarizes the various releases.</p>
<table border="1" class="docutils">
<colgroup>
<col width="23%" />
<col width="20%" />
<col width="17%" />
<col width="17%" />
<col width="24%" />
</colgroup>
<thead valign="bottom"> <!-- error pos (78) -->
<tr class="row-odd"><th class="head">Release</th>
<th class="head">Derived from</th>
<th class="head">Year</th>
<th class="head">Owner</th>
<th class="head">GPL compatible?</th>
</tr>
</thead>
<tbody valign="top">
<tr class="row-even"><td>0.9.0 thru 1.2</td>
<td>n/a</td>
```

* ERROR(RSC-005):

> Error while parsing file 'attribute "width" not allowed here; expected
> attribute "about", "accesskey", "aria-activedescendant", "aria-
> atomic", "aria-autocomplete", "aria-busy", "aria-checked", "aria-
> controls", "aria-describedat", "aria-describedby", "aria-disabled",
> "aria-dropeffect", "aria-expanded", "aria-flowto", "aria-grabbed",
> "aria-haspopup", "aria-hidden", "aria-invalid", "aria-label", "aria-
> labelledby", "aria-level", "aria-live", "aria-multiline", "aria-
> multiselectable", "aria-orientation", "aria-owns", "aria-posinset",
> "aria-pressed", "aria-readonly", "aria-relevant", "aria-required",
> "aria-selected", "aria-setsize", "aria-sort", "aria-valuemax", "aria-
> valuemin", "aria-valuenow", "aria-valuetext", "class", "colspan",
> "content", "contenteditable", "contextmenu", "datatype", "dir",
> "draggable", "dropzone", "headers", "hidden", "id", "inlist",
> "itemid", "itemprop", "itemref", "itemscope", "itemtype", "lang",
> "ns1:type", "ns2:alphabet", "ns2:ph", "onabort", "onblur",
> "oncanplay", "oncanplaythrough", "onchange", "onclick",
> "oncontextmenu", "ondblclick", "ondrag", "ondragend", "ondragenter",
> "ondragleave", "ondragover", "ondragstart", "ondrop",
> "ondurationchange", "onemptied", "onended", "onerror", "onfocus",
> "oninput", "oninvalid", "onkeydown", "onkeypress", "onkeyup",
> "onload", "onloadeddata", "onloadedmetadata", "onloadstart",
> "onmousedown", "onmousemove", "onmouseout", "onmouseover",
> "onmouseup", "onmousewheel", "onpause", "onplay", "onplaying",
> "onprogress", "onratechange", "onreadystatechange", "onreset",
> "onscroll", "onseeked", "onseeking", "onselect", "onshow",
> "onstalled", "onsubmit", "onsuspend", "ontimeupdate",
> "onvolumechange", "onwaiting", "prefix", "property", "rel",
> "resource", "rev", "role", "rowspan", "spellcheck", "style",
> "tabindex", "title", "typeof", "vocab", "xml:base", "xml:lang" or
> "xml:space" (with xmlns:ns1="http://www.idpf.org/2007/ops"
> xmlns:ns2="http://www.w3.org/2001/10/synthesis")'.

* pos: build/epub3/Python.epub/index.xhtml(52,21), etc:

```html
  <h1>Python 3.5.2 documentation</h1>
  <p>
    Welcome! This is
    the documentation for Python
    3.5.2, last updated Sep 28, 2016.
  </p>
  
  <p><strong>Parts of the documentation:</strong></p>
  <table class="contentstable" align="center"><tr>
    <td width="50%"> <!-- error pos (52) -->
      <p class="biglink"><a class="biglink" href="whatsnew/3.5.xhtml">What's new in Python 3.5?</a><br/>
        <span class="linkdescr"> or <a href="whatsnew/index.xhtml">all "What's new" documents</a> since 2.0</span></p>
      <p class="biglink"><a class="biglink" href="tutorial/index.xhtml">Tutorial</a><br/>
         <span class="linkdescr">start here</span></p>
      <p class="biglink"><a class="biglink" href="library/index.xhtml">Library Reference</a><br/>
         <span class="linkdescr">keep this under your pillow</span></p>
      <p class="biglink"><a class="biglink" href="reference/index.xhtml">Language Reference</a><br/>
         <span class="linkdescr">describes syntax and language elements</span></p>
      <p class="biglink"><a class="biglink" href="using/index.xhtml">Python Setup and Usage</a><br/>
         <span class="linkdescr">how to use Python on different platforms</span></p>
```

* ERROR(RSC-005):

> Error while parsing file 'attribute "width" not allowed here; expected
> attribute "about", "accesskey", "aria-activedescendant", "aria-
> atomic", "aria-autocomplete", "aria-busy", "aria-checked", "aria-
> controls", "aria-describedat", "aria-describedby", "aria-disabled",
> "aria-dropeffect", "aria-expanded", "aria-flowto", "aria-grabbed",
> "aria-haspopup", "aria-hidden", "aria-invalid", "aria-label", "aria-
> labelledby", "aria-level", "aria-live", "aria-multiline", "aria-
> multiselectable", "aria-orientation", "aria-owns", "aria-posinset",
> "aria-pressed", "aria-readonly", "aria-relevant", "aria-required",
> "aria-selected", "aria-setsize", "aria-sort", "aria-valuemax", "aria-
> valuemin", "aria-valuenow", "aria-valuetext", "class", "content",
> "contenteditable", "contextmenu", "datatype", "dir", "draggable",
> "dropzone", "hidden", "id", "inlist", "itemid", "itemprop", "itemref",
> "itemscope", "itemtype", "lang", "ns1:type", "ns2:alphabet", "ns2:ph",
> "onabort", "onblur", "oncanplay", "oncanplaythrough", "onchange",
> "onclick", "oncontextmenu", "ondblclick", "ondrag", "ondragend",
> "ondragenter", "ondragleave", "ondragover", "ondragstart", "ondrop",
> "ondurationchange", "onemptied", "onended", "onerror", "onfocus",
> "oninput", "oninvalid", "onkeydown", "onkeypress", "onkeyup",
> "onload", "onloadeddata", "onloadedmetadata", "onloadstart",
> "onmousedown", "onmousemove", "onmouseout", "onmouseover",
> "onmouseup", "onmousewheel", "onpause", "onplay", "onplaying",
> "onprogress", "onratechange", "onreadystatechange", "onreset",
> "onscroll", "onseeked", "onseeking", "onselect", "onshow",
> "onstalled", "onsubmit", "onsuspend", "ontimeupdate",
> "onvolumechange", "onwaiting", "prefix", "property", "rel",
> "resource", "rev", "role", "span", "spellcheck", "style", "tabindex",
> "title", "typeof", "vocab", "xml:base", "xml:lang" or "xml:space"
> (with xmlns:ns1="http://www.idpf.org/2007/ops"
> xmlns:ns2="http://www.w3.org/2001/10/synthesis")'.

* pos: build/epub3/Python.epub/license.xhtml(72,20), etc:

```html
<a class="reference external" href="http://www.zope.com/">http://www.zope.com/</a>).  In 2001, the Python Software Foundation (PSF, see
<a class="reference external" href="https://www.python.org/psf/">https://www.python.org/psf/</a>) was formed, a non-profit organization created
specifically to own Python-related Intellectual Property.  Zope Corporation is a
sponsoring member of the PSF.</p>
<p>All Python releases are Open Source (see <a class="reference external" href="https://opensource.org/">https://opensource.org/</a> for the Open
Source Definition). Historically, most, but not all, Python releases have also
been GPL-compatible; the table below summarizes the various releases.</p>
<table border="1" class="docutils">
<colgroup>
<col width="23%" /> <!-- error pos (72) -->
<col width="20%" />
<col width="17%" />
<col width="17%" />
<col width="24%" />
</colgroup>
<thead valign="bottom">
<tr class="row-odd"><th class="head">Release</th>
<th class="head">Derived from</th>
<th class="head">Year</th>
<th class="head">Owner</th>
```
***
**2016-09-30追記:**
渋川さんが提案中の [PR#2805](https://github.com/sphinx-doc/sphinx/pull/2805) でこの問題は **かなり** 解消する。valign, cellpadding, cellspacing は全て消えた。align と width が残っている。

残っている部分は CPython が自分で書いているテンプレートの問題。

Doc/tools/templates/indexcontent.html:
```
  <table class="contentstable" align="center"><tr>
    <td width="50%">
      <p class="biglink"><a class="biglink" href="{{ pathto("whatsnew/" + version) }}">{% trans %}What's new in Python {{ version }}?{% endtrans %}</a><br/>
        <span class="linkdescr"> {% trans whatsnew_index=pathto("whatsnew/index") %}or <a href="{{ whatsnew_index }}">all "What's new" documents</a> since 2.0{% endtrans %}</span></p>
<!--ほか全3箇所-->
```
どう直せばいいかは sphinx に倣う。まだみてない。

**2016-09-30 10:30**
[PR#2805](https://github.com/sphinx-doc/sphinx/pull/2805)、CPython 固有テンプレートともにまったく同じ問題として残っていた。

まず CPython 固有テンプレートは上記の通り Doc/tools/templates/indexcontent.html。そしてこれと完全に構造が同じテンプレートが sphinx のテーマに残ったまま。sphinx/themes/basic/defindex.html。
```
{#
    basic/defindex.html
    ~~~~~~~~~~~~~~~~~~~

    Default template for the "index" page.

    :copyright: Copyright 2007-2016 by the Sphinx team, see AUTHORS.
    :license: BSD, see LICENSE for details.
#}
{%- extends "layout.html" %}
{% set title = _('Overview') %}
{% block body %}
  <h1>{{ docstitle|e }}</h1>
  <p>
    {{ _('Welcome! This is') }}
    {% block description %}{{ _('the documentation for') }} {{ project|e }}
    {{ release|e }}{% if last_updated %}, {{ _('last updated') }} {{ last_updated|e }}{% endif %}{% endblock %}.
  </p>
  {% block tables %}
  <p><strong>{{ _('Indices and tables:') }}</strong></p>
  <table class="contentstable" align="center"><tr>
    <td width="50%">
      <p class="biglink"><a class="biglink" href="{{ pathto("contents") }}">{{ _('Complete Table of Contents') }}</a><br>
         <span class="linkdescr">{{ _('lists all sections and subsections') }}</span></p>
      <p class="biglink"><a class="biglink" href="{{ pathto("search") }}">{{ _('Search Page') }}</a><br>
         <span class="linkdescr">{{ _('search this documentation') }}</span></p>
    </td><td width="50%">
      <p class="biglink"><a class="biglink" href="{{ pathto("modindex") }}">{{ _('Global Module Index') }}</a><br>
         <span class="linkdescr">{{ _('quick access to all modules') }}</span></p>
      <p class="biglink"><a class="biglink" href="{{ pathto("genindex") }}">{{ _('General Index') }}</a><br>
         <span class="linkdescr">{{ _('all functions, classes, terms') }}</span></p>
    </td></tr>
  </table>
  {% endblock %}
{% endblock %}
```
