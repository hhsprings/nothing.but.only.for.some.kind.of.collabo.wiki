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

# 一筋縄ではいかない全エラー #
* dc:description 問題は今でも解決できる。
* 「Entity 'xxx' not defined」は自明で、比較的対応しやすいはず。

## ERROR(RSC-005) ##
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

## ERROR(RSC-005) ##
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

## ERROR(RSC-005) ##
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

## ERROR(RSC-005) ##
> Error while parsing file 'attribute "frame" not allowed here; expected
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

* pos: build/epub3/Python.epub/distributing/index.xhtml(51,62), etc:

```html
      </ul>
    </div>  

    <div class="document">
      <div class="documentwrapper">
          <div class="body" role="main">
            
  <div class="section" id="distributing-python-modules">
<span id="distributing-index"></span><h1>Distributing Python Modules</h1>
<table class="docutils field-list" frame="void" rules="none"> <!-- error pos (51) -->
<col class="field-name" />
<col class="field-body" />
<tbody valign="top">
<tr class="field-odd field"><th class="field-name">Email:</th><td class="field-body"><a class="reference external" href="mailto:distutils-sig&#37;&#52;&#48;python&#46;org">distutils-sig<span>&#64;</span>python<span>&#46;</span>org</a></td>
</tr>
</tbody>
</table>
<p>As a popular open source development project, Python has an active
supporting community of contributors and users that also make their software
available for other Python developers to use under open source license terms.</p>
```

## ERROR(RSC-005) ##
> Error while parsing file 'attribute "rules" not allowed here; expected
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

* pos: build/epub3/Python.epub/distributing/index.xhtml(51,62), etc:

```html
      </ul>
    </div>  

    <div class="document">
      <div class="documentwrapper">
          <div class="body" role="main">
            
  <div class="section" id="distributing-python-modules">
<span id="distributing-index"></span><h1>Distributing Python Modules</h1>
<table class="docutils field-list" frame="void" rules="none"> <!-- error pos (51) -->
<col class="field-name" />
<col class="field-body" />
<tbody valign="top">
<tr class="field-odd field"><th class="field-name">Email:</th><td class="field-body"><a class="reference external" href="mailto:distutils-sig&#37;&#52;&#48;python&#46;org">distutils-sig<span>&#64;</span>python<span>&#46;</span>org</a></td>
</tr>
</tbody>
</table>
<p>As a popular open source development project, Python has an active
supporting community of contributors and users that also make their software
available for other Python developers to use under open source license terms.</p>
```

## ERROR(RSC-005) ##
> Error while parsing file 'attribute "rules" not allowed here; expected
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
> "dropzone", "hidden", "inlist", "itemid", "itemprop", "itemref",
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

* pos: build/epub3/Python.epub/distutils/configfile.xhtml(159,69), etc:

```html
<div class="admonition seealso">
<p class="first admonition-title">See also</p>
<dl class="last docutils">
<dt><a class="reference internal" href="../install/index.xhtml#inst-config-syntax"><span class="std std-ref">Syntax of config files</span></a> in &#8220;Installing Python Modules&#8221;</dt>
<dd>More information on the configuration files is available in the manual for
system administrators.</dd>
</dl>
</div>
<p class="rubric">Footnotes</p>
<table class="docutils footnote" frame="void" id="id2" rules="none"> <!-- error pos (159) -->
<colgroup><col class="label" /><col /></colgroup>
<tbody valign="top">
<tr><td class="label"><a class="fn-backref" href="#id1">[1]</a></td><td>This ideal probably won&#8217;t be achieved until auto-configuration is fully
supported by the Distutils.</td></tr>
</tbody>
</table>
</div>


          </div>
```

## ERROR(RSC-005) ##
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

## ERROR(RSC-005) ##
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

## ERROR(RSC-005) ##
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

## ERROR(RSC-005) ##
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

## ERROR(RSC-005) ##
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

## ERROR(RSC-005) ##
> Error while parsing file 'element "dl" incomplete; missing required
> element "dd"'.

* pos: build/epub3/Python.epub/genindex-A.xhtml(130,12), etc:

```html

        
  <dt><a href="library/os.xhtml#os.abort">(in module os)</a>
  </dt>

        
  <dt><a href="library/threading.xhtml#threading.Barrier.abort">(threading.Barrier method)</a>
  </dt>

      </dl></dd> <!-- error pos (130) -->
      
  <dt><a href="library/curses.panel.xhtml#curses.panel.Panel.above">above() (curses.panel.Panel method)</a>
  </dt>

      
  <dt>
    abs
  </dt>

      <dd><dl>
```

## ERROR(RSC-005) ##
> Error while parsing file 'element "span" not allowed here; expected
> the element end-tag or element "li"'.

* pos: build/epub3/Python.epub/library/time.xhtml(73,20), etc:

```html
year, at 0 hours, the &#8220;time since the epoch&#8221; is zero.  For Unix, the epoch is
1970.  To find out what the epoch is, look at <code class="docutils literal"><span class="pre">gmtime(0)</span></code>.</li>
</ul>
<ul class="simple" id="index-1">
<li>The functions in this module may not handle dates and times before the epoch or
far in the future.  The cut-off point in the future is determined by the C
library; for 32-bit systems, it is typically in 2038.</li>
</ul>
<ul class="simple" id="time-y2kissues">
<span id="index-2"></span><li><strong>Year 2000 (Y2K) issues</strong>: Python depends on the platform&#8217;s C library, which <!-- error pos (73) -->
generally doesn&#8217;t have year 2000 issues, since all dates and times are
represented internally as seconds since the epoch.  Function <a class="reference internal" href="#time.strptime" title="time.strptime"><code class="xref py py-func docutils literal"><span class="pre">strptime()</span></code></a>
can parse 2-digit years when given <code class="docutils literal"><span class="pre">%y</span></code> format code.  When 2-digit years are
parsed, they are converted according to the POSIX and ISO C standards: values
69&#8211;99 are mapped to 1969&#8211;1999, and values 0&#8211;68 are mapped to 2000&#8211;2068.</li>
</ul>
<ul class="simple" id="index-3">
<li>UTC is Coordinated Universal Time (formerly known as Greenwich Mean Time, or
GMT).  The acronym UTC is not a mistake but a compromise between English and
French.</li>
```

## ERROR(RSC-005) ##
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

## ERROR(RSC-005) ##
> Error while parsing file 'value of attribute "href" is invalid; must
> be a URI'.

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


## ERROR(RSC-007) ##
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

## ERROR(RSC-011) ##
> Found a reference to a resource that is not a spine item.

* pos: build/epub3/Python.epub/about.xhtml(39,33), etc:

```html
          <a href="bugs.xhtml" title="Dealing with Bugs"
             accesskey="N">next</a> |</li>
        <li class="right" >
          <a href="glossary.xhtml" title="Glossary"
             accesskey="P">previous</a> |</li>
        <li><img src="_static/py.png" alt=""
                 style="vertical-align: middle; margin-top: -1px"/></li>
        <li><a href="https://www.python.org/">Python</a> &#187;</li>
        <li>
          <a href="index.xhtml">3.5.2 Documentation</a> &#187; <!-- error pos (39) -->
        </li>
 
      </ul>
    </div>  

    <div class="document">
      <div class="documentwrapper">
          <div class="body" role="main">
            
  <div class="section" id="about-these-documents">
```

## ERROR(RSC-012) ##
> Fragment identifier is not defined.

* pos: build/epub3/Python.epub/bugs.xhtml(157,17), etc:

```html
      </ul>
    </div>  
    <div class="footer">
    &#169; <a href="copyright.xhtml">Copyright</a> 2001-2016, Python Software Foundation.
    <br />
    The Python Software Foundation is a non-profit corporation.
    <a href="https://www.python.org/psf/donations/">Please donate.</a>
    <br />
    Last updated on Sep 28, 2016.
    <a href="#">Found a bug</a>? <!-- error pos (157) -->
    <br />
    Created using <a href="http://sphinx.pocoo.org/">Sphinx</a> 1.4.6.
    </div>

  </body>
</html>
```

## ERROR(RSC-020) ##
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

# STEP1: まずは conf.py の設定を忘れずに #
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

# STEP2: Entity 'xxx' not defined 問題 #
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

