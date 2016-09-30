* ERROR(RSC-012):

> Fragment identifier is not defined.

ということだが、物によって違うように思う。まだどの原因も特定していないが、想像ではビルダのコードそのもの、ビルダ内部の jinja2 テンプレート、ユーザテンプレート、そしてもちろん rst そのもの、のいずれにも問題がある可能性がある。どうも最後のものが多いんじゃないだろうか、という気もする。

ひとまず何の特定もしないまま CPython での全部書き出しておく。

* pos: build/epub3/Python.epub/copyright.xhtml(91,24):

```html
                 style="vertical-align: middle; margin-top: -1px"/></li>
        <li><a href="https://www.python.org/">Python</a> &#187;</li>
        <li>
          <a href="index.xhtml">3.5.2 Documentation</a> &#187;
        </li>
 
      </ul>
    </div>  
    <div class="footer">
    &#169; <a href="#">Copyright</a> 2001-2016, Python Software Foundation. <!-- error pos (91) -->
    <br />
    The Python Software Foundation is a non-profit corporation.
    <a href="https://www.python.org/psf/donations/">Please donate.</a>
    <br />
    Last updated on Sep 28, 2016.
    <a href="bugs.xhtml">Found a bug</a>?
    <br />
    Created using <a href="http://sphinx.pocoo.org/">Sphinx</a> 1.4.6.
    </div>

```

* pos: build/epub3/Python.epub/genindex-all.xhtml(433,49):

```html
  </dt>

      
  <dt>
    -?
  </dt>

      <dd><dl>
        
  <dt><a href="using/cmdline.xhtml#cmdoption-?">command line option</a> <!-- error pos (433) -->
  </dt>

      </dl></dd>
      
  <dt>
    -a, --annotate
  </dt>

      <dd><dl>
        
```

* pos: build/epub3/Python.epub/genindex-all.xhtml(1537,52):

```html
  <dt><a href="reference/datamodel.xhtml#object.__and__">(object method)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#object.__anext__">__anext__() (object method)</a>
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-34">__annotations__ (function attribute)</a> <!-- error pos (1537) -->
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#object.__await__">__await__() (object method)</a>
  </dt>

      
  <dt><a href="library/stdtypes.xhtml#class.__bases__">__bases__ (class attribute)</a>, <a href="reference/datamodel.xhtml#index-47">[1]</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-all.xhtml(1609,52):

```html
  </dt>

      <dd><dl>
        
  <dt><a href="library/unittest.mock.xhtml#unittest.mock.Mock.__class__">(unittest.mock.Mock attribute)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-34">__closure__ (function attribute)</a> <!-- error pos (1609) -->
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-34">__code__ (function attribute)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#index-52">(function object attribute)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-all.xhtml(1613,52):

```html
  <dt><a href="library/unittest.mock.xhtml#unittest.mock.Mock.__class__">(unittest.mock.Mock attribute)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-34">__closure__ (function attribute)</a>
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-34">__code__ (function attribute)</a> <!-- error pos (1613) -->
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#index-52">(function object attribute)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#object.__complex__">__complex__() (object method)</a>
```

* pos: build/epub3/Python.epub/genindex-all.xhtml(1677,52):

```html
  <dt><a href="library/constants.xhtml#__debug__">(built-in variable)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="library/copy.xhtml#index-1">__deepcopy__() (copy protocol)</a>
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-34">__defaults__ (function attribute)</a> <!-- error pos (1677) -->
  </dt>

      
  <dt><a href="library/io.xhtml#io.IOBase.__del__">__del__() (io.IOBase method)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#object.__del__">(object method)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-all.xhtml(1726,52):

```html
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-47">__dict__ (class attribute)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#index-34">(function attribute)</a> <!-- error pos (1726) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-51">(instance attribute)</a>
  </dt>

        
  <dt><a href="c-api/module.xhtml#index-3">(module attribute)</a>, <a href="reference/datamodel.xhtml#index-42">[1]</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-all.xhtml(1766,52):

```html
  <dt><a href="reference/datamodel.xhtml#object.__divmod__">__divmod__() (object method)</a>
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-47">__doc__ (class attribute)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#index-34">(function attribute)</a> <!-- error pos (1766) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-36">(method attribute)</a>
  </dt>

        
  <dt><a href="c-api/module.xhtml#index-2">(module attribute)</a>, <a href="reference/datamodel.xhtml#index-43">[1]</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-all.xhtml(1975,52):

```html
  </dt>

      <dd><dl>
        
  <dt><a href="library/pickle.xhtml#object.__getstate__">(object method)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-34">__globals__ (function attribute)</a> <!-- error pos (1975) -->
  </dt>

      
  <dt><a href="library/operator.xhtml#operator.__gt__">__gt__() (in module operator)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#index-10">(instance method)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-all.xhtml(2228,52):

```html
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#object.__ixor__">(object method)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-34">__kwdefaults__ (function attribute)</a> <!-- error pos (2228) -->
  </dt>

      
  <dt><a href="library/operator.xhtml#operator.__le__">__le__() (in module operator)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#index-10">(instance method)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-all.xhtml(2360,52):

```html
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-47">__module__ (class attribute)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#index-34">(function attribute)</a> <!-- error pos (2360) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-36">(method attribute)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="library/stdtypes.xhtml#class.__mro__">__mro__ (class attribute)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-all.xhtml(2392,52):

```html
  <dt><a href="reference/import.xhtml#__name__">__name__</a>
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#class.__name__">(class attribute)</a>, <a href="reference/datamodel.xhtml#index-47">[1]</a>
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-34">(function attribute)</a> <!-- error pos (2392) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-36">(method attribute)</a>
  </dt>

        
  <dt><a href="c-api/module.xhtml#index-2">(module attribute)</a>, <a href="c-api/module.xhtml#index-4">[1]</a>, <a href="reference/datamodel.xhtml#index-43">[2]</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-all.xhtml(8285,49):

```html
        
  <dt><a href="library/tarfile.xhtml#cmdoption--test">--test &lt;tarfile&gt;</a>
  </dt>

        
  <dt><a href="using/cmdline.xhtml#cmdoption--version">--version</a>
  </dt>

        
  <dt><a href="using/cmdline.xhtml#cmdoption-?">-?</a> <!-- error pos (8285) -->
  </dt>

        
  <dt><a href="using/cmdline.xhtml#cmdoption-B">-B</a>
  </dt>

        
  <dt><a href="using/cmdline.xhtml#cmdoption-E">-E</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-all.xhtml(17081,41):

```html
      
  <dt><a href="library/msilib.xhtml#msilib.gen_uuid">gen_uuid() (in module msilib)</a>
  </dt>

      
  <dt><a href="distutils/apiref.xhtml#distutils.fancy_getopt.FancyGetopt.generate_help">generate_help() (distutils.fancy_getopt.FancyGetopt method)</a>
  </dt>

      
  <dt><a href="glossary.xhtml#index-14">generator</a>, <a href="glossary.xhtml#term-generator"><strong>[1]</strong></a> <!-- error pos (17081) -->
  </dt>

      <dd><dl>
        
  <dt><a href="reference/expressions.xhtml#index-17">expression</a>
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-37">function</a>, <a href="reference/expressions.xhtml#index-18">[1]</a>, <a href="reference/simple_stmts.xhtml#index-23">[2]</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-all.xhtml(17117,41):

```html
  <dt><a href="library/email.generator.xhtml#email.generator.Generator">(class in email.generator)</a>
  </dt>

        
  <dt><a href="library/typing.xhtml#typing.Generator">(class in typing)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="glossary.xhtml#index-15">generator expression</a>, <a href="glossary.xhtml#term-generator-expression"><strong>[1]</strong></a> <!-- error pos (17117) -->
  </dt>

      
  <dt><a href="glossary.xhtml#term-generator-iterator"><strong>generator iterator</strong></a>
  </dt>

      
  <dt><a href="library/exceptions.xhtml#GeneratorExit">GeneratorExit</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-all.xhtml(19389,52):

```html
    global
  </dt>

      <dd><dl>
        
  <dt><a href="reference/simple_stmts.xhtml#index-39">name binding</a>
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-34">namespace</a> <!-- error pos (19389) -->
  </dt>

        
  <dt><a href="reference/simple_stmts.xhtml#index-19">statement</a>, <a href="reference/simple_stmts.xhtml#index-39">[1]</a>
  </dt>

      </dl></dd>
      
  <dt><a href="c-api/init.xhtml#index-17">global interpreter lock</a>, <a href="glossary.xhtml#term-global-interpreter-lock"><strong>[1]</strong></a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-all.xhtml(27450,52):

```html
  <dt><a href="reference/executionmodel.xhtml#index-3">namespace</a>, <a href="glossary.xhtml#term-namespace"><strong>[1]</strong></a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/import.xhtml#index-5">: package</a>
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-34">global</a> <!-- error pos (27450) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-43">module</a>
  </dt>

      </dl></dd>
      
  <dt><a href="library/argparse.xhtml#argparse.Namespace">Namespace (class in argparse)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-C.xhtml(2007,49):

```html
        
  <dt><a href="library/tarfile.xhtml#cmdoption--test">--test &lt;tarfile&gt;</a>
  </dt>

        
  <dt><a href="using/cmdline.xhtml#cmdoption--version">--version</a>
  </dt>

        
  <dt><a href="using/cmdline.xhtml#cmdoption-?">-?</a> <!-- error pos (2007) -->
  </dt>

        
  <dt><a href="using/cmdline.xhtml#cmdoption-B">-B</a>
  </dt>

        
  <dt><a href="using/cmdline.xhtml#cmdoption-E">-E</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-G.xhtml(122,41):

```html
      
  <dt><a href="library/msilib.xhtml#msilib.gen_uuid">gen_uuid() (in module msilib)</a>
  </dt>

      
  <dt><a href="distutils/apiref.xhtml#distutils.fancy_getopt.FancyGetopt.generate_help">generate_help() (distutils.fancy_getopt.FancyGetopt method)</a>
  </dt>

      
  <dt><a href="glossary.xhtml#index-14">generator</a>, <a href="glossary.xhtml#term-generator"><strong>[1]</strong></a> <!-- error pos (122) -->
  </dt>

      <dd><dl>
        
  <dt><a href="reference/expressions.xhtml#index-17">expression</a>
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-37">function</a>, <a href="reference/expressions.xhtml#index-18">[1]</a>, <a href="reference/simple_stmts.xhtml#index-23">[2]</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-G.xhtml(158,41):

```html
  <dt><a href="library/email.generator.xhtml#email.generator.Generator">(class in email.generator)</a>
  </dt>

        
  <dt><a href="library/typing.xhtml#typing.Generator">(class in typing)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="glossary.xhtml#index-15">generator expression</a>, <a href="glossary.xhtml#term-generator-expression"><strong>[1]</strong></a> <!-- error pos (158) -->
  </dt>

      
  <dt><a href="glossary.xhtml#term-generator-iterator"><strong>generator iterator</strong></a>
  </dt>

      
  <dt><a href="library/exceptions.xhtml#GeneratorExit">GeneratorExit</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-G.xhtml(2430,52):

```html
    global
  </dt>

      <dd><dl>
        
  <dt><a href="reference/simple_stmts.xhtml#index-39">name binding</a>
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-34">namespace</a> <!-- error pos (2430) -->
  </dt>

        
  <dt><a href="reference/simple_stmts.xhtml#index-19">statement</a>, <a href="reference/simple_stmts.xhtml#index-39">[1]</a>
  </dt>

      </dl></dd>
      
  <dt><a href="c-api/init.xhtml#index-17">global interpreter lock</a>, <a href="glossary.xhtml#term-global-interpreter-lock"><strong>[1]</strong></a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-N.xhtml(266,52):

```html
  <dt><a href="reference/executionmodel.xhtml#index-3">namespace</a>, <a href="glossary.xhtml#term-namespace"><strong>[1]</strong></a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/import.xhtml#index-5">: package</a>
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-34">global</a> <!-- error pos (266) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-43">module</a>
  </dt>

      </dl></dd>
      
  <dt><a href="library/argparse.xhtml#argparse.Namespace">Namespace (class in argparse)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-Symbols.xhtml(401,49):

```html
  </dt>

      
  <dt>
    -?
  </dt>

      <dd><dl>
        
  <dt><a href="using/cmdline.xhtml#cmdoption-?">command line option</a> <!-- error pos (401) -->
  </dt>

      </dl></dd>
      
  <dt>
    -a, --annotate
  </dt>

      <dd><dl>
        
```

* pos: build/epub3/Python.epub/genindex-_.xhtml(110,52):

```html
  <dt><a href="reference/datamodel.xhtml#object.__and__">(object method)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#object.__anext__">__anext__() (object method)</a>
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-34">__annotations__ (function attribute)</a> <!-- error pos (110) -->
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#object.__await__">__await__() (object method)</a>
  </dt>

      
  <dt><a href="library/stdtypes.xhtml#class.__bases__">__bases__ (class attribute)</a>, <a href="reference/datamodel.xhtml#index-47">[1]</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-_.xhtml(182,52):

```html
  </dt>

      <dd><dl>
        
  <dt><a href="library/unittest.mock.xhtml#unittest.mock.Mock.__class__">(unittest.mock.Mock attribute)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-34">__closure__ (function attribute)</a> <!-- error pos (182) -->
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-34">__code__ (function attribute)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#index-52">(function object attribute)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-_.xhtml(186,52):

```html
  <dt><a href="library/unittest.mock.xhtml#unittest.mock.Mock.__class__">(unittest.mock.Mock attribute)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-34">__closure__ (function attribute)</a>
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-34">__code__ (function attribute)</a> <!-- error pos (186) -->
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#index-52">(function object attribute)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#object.__complex__">__complex__() (object method)</a>
```

* pos: build/epub3/Python.epub/genindex-_.xhtml(250,52):

```html
  <dt><a href="library/constants.xhtml#__debug__">(built-in variable)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="library/copy.xhtml#index-1">__deepcopy__() (copy protocol)</a>
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-34">__defaults__ (function attribute)</a> <!-- error pos (250) -->
  </dt>

      
  <dt><a href="library/io.xhtml#io.IOBase.__del__">__del__() (io.IOBase method)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#object.__del__">(object method)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-_.xhtml(299,52):

```html
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-47">__dict__ (class attribute)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#index-34">(function attribute)</a> <!-- error pos (299) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-51">(instance attribute)</a>
  </dt>

        
  <dt><a href="c-api/module.xhtml#index-3">(module attribute)</a>, <a href="reference/datamodel.xhtml#index-42">[1]</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-_.xhtml(339,52):

```html
  <dt><a href="reference/datamodel.xhtml#object.__divmod__">__divmod__() (object method)</a>
  </dt>

      
  <dt><a href="reference/datamodel.xhtml#index-47">__doc__ (class attribute)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#index-34">(function attribute)</a> <!-- error pos (339) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-36">(method attribute)</a>
  </dt>

        
  <dt><a href="c-api/module.xhtml#index-2">(module attribute)</a>, <a href="reference/datamodel.xhtml#index-43">[1]</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex-_.xhtml(548,52):

```html
  </dt>

      <dd><dl>
        
  <dt><a href="library/pickle.xhtml#object.__getstate__">(object method)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-34">__globals__ (function attribute)</a> <!-- error pos (548) -->
  </dt>

      
  <dt><a href="library/operator.xhtml#operator.__gt__">__gt__() (in module operator)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#index-10">(instance method)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-_.xhtml(801,52):

```html
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#object.__ixor__">(object method)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-34">__kwdefaults__ (function attribute)</a> <!-- error pos (801) -->
  </dt>

      
  <dt><a href="library/operator.xhtml#operator.__le__">__le__() (in module operator)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#index-10">(instance method)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-_.xhtml(933,52):

```html
  </dt>

      </dl></dd>
      
  <dt><a href="reference/datamodel.xhtml#index-47">__module__ (class attribute)</a>
  </dt>

      <dd><dl>
        
  <dt><a href="reference/datamodel.xhtml#index-34">(function attribute)</a> <!-- error pos (933) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-36">(method attribute)</a>
  </dt>

      </dl></dd>
      
  <dt><a href="library/stdtypes.xhtml#class.__mro__">__mro__ (class attribute)</a>
  </dt>
```

* pos: build/epub3/Python.epub/genindex-_.xhtml(965,52):

```html
  <dt><a href="reference/import.xhtml#__name__">__name__</a>
  </dt>

      <dd><dl>
        
  <dt><a href="library/stdtypes.xhtml#class.__name__">(class attribute)</a>, <a href="reference/datamodel.xhtml#index-47">[1]</a>
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-34">(function attribute)</a> <!-- error pos (965) -->
  </dt>

        
  <dt><a href="reference/datamodel.xhtml#index-36">(method attribute)</a>
  </dt>

        
  <dt><a href="c-api/module.xhtml#index-2">(module attribute)</a>, <a href="c-api/module.xhtml#index-4">[1]</a>, <a href="reference/datamodel.xhtml#index-43">[2]</a>
  </dt>

```

* pos: build/epub3/Python.epub/genindex.xhtml(25,28):

```html
 

  </head>
  <body role="document">  
    <div class="related" role="navigation" aria-label="related navigation">
      <h3>Navigation</h3>
      <ul>
        <li class="right" style="margin-right: 10px">
          <a href="#" title="General Index"
             accesskey="I">index</a></li> <!-- error pos (25) -->
        <li class="right" >
          <a href="py-modindex.xhtml" title="Python Module Index"
             >modules</a> |</li>
        <li><img src="_static/py.png" alt=""
                 style="vertical-align: middle; margin-top: -1px"/></li>
        <li><a href="https://www.python.org/">Python</a> &#187;</li>
        <li>
          <a href="index.xhtml">3.5.2 Documentation</a> &#187;
        </li>
 
```

* pos: build/epub3/Python.epub/genindex.xhtml(93,15):

```html
          </div>
      </div>
      <div class="clearer"></div>
    </div>  
    <div class="related" role="navigation" aria-label="related navigation">
      <h3>Navigation</h3>
      <ul>
        <li class="right" style="margin-right: 10px">
          <a href="#" title="General Index"
             >index</a></li> <!-- error pos (93) -->
        <li class="right" >
          <a href="py-modindex.xhtml" title="Python Module Index"
             >modules</a> |</li>
        <li><img src="_static/py.png" alt=""
                 style="vertical-align: middle; margin-top: -1px"/></li>
        <li><a href="https://www.python.org/">Python</a> &#187;</li>
        <li>
          <a href="index.xhtml">3.5.2 Documentation</a> &#187;
        </li>
 
```

* pos: build/epub3/Python.epub/index.xhtml(33,23):

```html
          <a href="genindex.xhtml" title="General Index"
             accesskey="I">index</a></li>
        <li class="right" >
          <a href="py-modindex.xhtml" title="Python Module Index"
             >modules</a> |</li>
        <li><img src="_static/py.png" alt=""
                 style="vertical-align: middle; margin-top: -1px"/></li>
        <li><a href="https://www.python.org/">Python</a> &#187;</li>
        <li>
          <a href="#">3.5.2 Documentation</a> &#187; <!-- error pos (33) -->
        </li>
 
      </ul>
    </div>  

    <div class="document">
      <div class="documentwrapper">
          <div class="body" role="main">
            
  <h1>Python 3.5.2 documentation</h1>
```

* pos: build/epub3/Python.epub/index.xhtml(125,23):

```html
          <a href="genindex.xhtml" title="General Index"
             >index</a></li>
        <li class="right" >
          <a href="py-modindex.xhtml" title="Python Module Index"
             >modules</a> |</li>
        <li><img src="_static/py.png" alt=""
                 style="vertical-align: middle; margin-top: -1px"/></li>
        <li><a href="https://www.python.org/">Python</a> &#187;</li>
        <li>
          <a href="#">3.5.2 Documentation</a> &#187; <!-- error pos (125) -->
        </li>
 
      </ul>
    </div>  
    <div class="footer">
    &#169; <a href="copyright.xhtml">Copyright</a> 2001-2016, Python Software Foundation.
    <br />
    The Python Software Foundation is a non-profit corporation.
    <a href="https://www.python.org/psf/donations/">Please donate.</a>
    <br />
```

* pos: build/epub3/Python.epub/py-modindex.xhtml(31,15):

```html
  <body role="document">  
    <div class="related" role="navigation" aria-label="related navigation">
      <h3>Navigation</h3>
      <ul>
        <li class="right" style="margin-right: 10px">
          <a href="genindex.xhtml" title="General Index"
             accesskey="I">index</a></li>
        <li class="right" >
          <a href="#" title="Python Module Index"
             >modules</a> |</li> <!-- error pos (31) -->
        <li><img src="_static/py.png" alt=""
                 style="vertical-align: middle; margin-top: -1px"/></li>
        <li><a href="https://www.python.org/">Python</a> &#187;</li>
        <li>
          <a href="index.xhtml">3.5.2 Documentation</a> &#187;
        </li>
 
      </ul>
    </div>  

```

* pos: build/epub3/Python.epub/py-modindex.xhtml(1832,15):

```html
    </div>  
    <div class="related" role="navigation" aria-label="related navigation">
      <h3>Navigation</h3>
      <ul>
        <li class="right" style="margin-right: 10px">
          <a href="genindex.xhtml" title="General Index"
             >index</a></li>
        <li class="right" >
          <a href="#" title="Python Module Index"
             >modules</a> |</li> <!-- error pos (1832) -->
        <li><img src="_static/py.png" alt=""
                 style="vertical-align: middle; margin-top: -1px"/></li>
        <li><a href="https://www.python.org/">Python</a> &#187;</li>
        <li>
          <a href="index.xhtml">3.5.2 Documentation</a> &#187;
        </li>
 
      </ul>
    </div>  
    <div class="footer">
```

* pos: build/epub3/Python.epub/whatsnew/2.5.xhtml(1031,287):

```html
<div class="highlight-python3"><div class="highlight"><pre><span></span><span class="gp">&gt;&gt;&gt; </span><span class="n">quit</span>
<span class="go">&#39;Use Ctrl-D (i.e. EOF) to exit.&#39;</span>
</pre></div>
</div>
<p>In Python 2.5, <code class="docutils literal"><span class="pre">quit</span></code> and <code class="docutils literal"><span class="pre">exit</span></code> are now objects that still produce string
representations of themselves, but are also callable. Newbies who try <code class="docutils literal"><span class="pre">quit()</span></code>
or <code class="docutils literal"><span class="pre">exit()</span></code> will now exit the interpreter as they expect.  (Implemented by
Georg Brandl.)</p>
<p>The Python executable now accepts the standard long options  <a class="reference internal" href="../using/cmdline.xhtml#cmdoption--help"><code class="xref std std-option docutils literal"><span class="pre">--help</span></code></a>
and <a class="reference internal" href="../using/cmdline.xhtml#cmdoption--version"><code class="xref std std-option docutils literal"><span class="pre">--version</span></code></a>; on Windows,  it also accepts the <a class="reference internal" href="../using/cmdline.xhtml#cmdoption-?"><code class="xref std std-option docutils literal"><span class="pre">/?</span></code></a> option <!-- error pos (1031) -->
for displaying a help message. (Implemented by Georg Brandl.)</p>
</div>
<div class="section" id="optimizations">
<span id="opts"></span><h3>Optimizations</h3>
<p>Several of the optimizations were developed at the NeedForSpeed sprint, an event
held in Reykjavik, Iceland, from May 21&#8211;28 2006. The sprint focused on speed
enhancements to the CPython implementation and was funded by EWT LLC with local
support from CCP Games.  Those optimizations added at this sprint are specially
marked in the following list.</p>
<ul class="simple">
```
***
**2016-09-30**
Fragment が単独の「#」のものについては新しい sphinx で考慮され、問題がなくなる。ほかもほとんどが解消している模様。

残りはどうやら全て「.. cmdoption:: 」関係らしい。これ、
```
c:\Users\hhsprings\cpython-v3.5.2\Doc\whatsnew\3.0.rst:905: WARNING: unknown option: -3
```
のように警告を受けているのに関係ある? ただ、バリデータからのエラーは全て「.. cmdoption:: -?」だけになったようで、だとするとエスケープの問題だったりするか?

**2016-09-30 16:20**
コマンドラインオプション -? へのリンクは少なくとも html をブラウザで読む限りは何か不都合が起きているわけではない。

バリデータがちょんぼ、てことはない?

**2016-09-30 16:20**
I got it. これ、urlencode しなきゃダメなヤツじゃないかな? 「?」は parameter part なはず。
