# 未整理もしくは調査中 #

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
