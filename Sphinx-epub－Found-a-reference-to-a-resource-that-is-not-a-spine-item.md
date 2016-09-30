* ERROR(RSC-011):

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

Sphinx か CPython 固有か。docutils ではない気がする。

**2016-09-30 11:10**
[PR#2805](https://github.com/sphinx-doc/sphinx/pull/2805) でこの問題は解消。なんだろう、sphinx の問題と思ってなかったので意外だ。