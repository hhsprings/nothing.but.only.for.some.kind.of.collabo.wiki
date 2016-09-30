* ERROR(RSC-005):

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

「html5対応」としてやらないと多分クロスブラウザ問題に直面する。とはいえ、&lt;li id="index-2"&gt; か &lt;li&gt;&lt;span id="index-2"&gt; ということだとは思う。これは誰がやっている? Sphinx な気がするが…?

**2016-09-30 11:10**
[PR#2805](https://github.com/sphinx-doc/sphinx/pull/2805) でも問題は解消しないが、構造は変更されている:

```html
year, at 0 hours, the &#8220;time since the epoch&#8221; is zero.  For Unix, the epoch is
1970.  To find out what the epoch is, look at <code class="docutils literal"><span class="pre">gmtime(0)</span></code>.</p></li>
</ul>
<ul class="simple" id="index-1">
<li><p>The functions in this module may not handle dates and times before the epoch or
far in the future.  The cut-off point in the future is determined by the C
library; for 32-bit systems, it is typically in 2038.</p></li>
</ul>
<ul class="simple" id="time-y2kissues">
<span id="index-2"></span><li><p><strong>Year 2000 (Y2K) issues</strong>: Python depends on the platform&#8217;s C library, which <!-- error pos (73) -->
generally doesn&#8217;t have year 2000 issues, since all dates and times are
represented internally as seconds since the epoch.  Function <a class="reference internal" href="#time.strptime" title="time.strptime"><code class="xref py py-func docutils literal"><span class="pre">strptime()</span></code></a>
can parse 2-digit years when given <code class="docutils literal"><span class="pre">%y</span></code> format code.  When 2-digit years are
parsed, they are converted according to the POSIX and ISO C standards: values
69&#8211;99 are mapped to 1969&#8211;1999, and values 0&#8211;68 are mapped to 2000&#8211;2068.</p></li>
</ul>
<ul class="simple" id="index-3">
<li><p>UTC is Coordinated Universal Time (formerly known as Greenwich Mean Time, or
GMT).  The acronym UTC is not a mistake but a compromise between English and
French.</p></li>
```
li→p という構造になった模様。

**2016-09-30 11:30**
上でみえている time.xhtml については該当する rst はこうなってる:

```rest
An explanation of some terminology and conventions is in order.

.. index:: single: epoch

* The :dfn:`epoch` is the point where the time starts.  On January 1st of that
  year, at 0 hours, the "time since the epoch" is zero.  For Unix, the epoch is
  1970.  To find out what the epoch is, look at ``gmtime(0)``.

.. index:: single: Year 2038

* The functions in this module may not handle dates and times before the epoch or
  far in the future.  The cut-off point in the future is determined by the C
  library; for 32-bit systems, it is typically in 2038.

.. index::
   single: Year 2000
   single: Y2K

.. _time-y2kissues:

* **Year 2000 (Y2K) issues**: Python depends on the platform's C library, which
  generally doesn't have year 2000 issues, since all dates and times are
  represented internally as seconds since the epoch.  Function :func:`strptime`
  can parse 2-digit years when given ``%y`` format code.  When 2-digit years are
  parsed, they are converted according to the POSIX and ISO C standards: values
  69--99 are mapped to 1969--1999, and values 0--68 are mapped to 2000--2068.

.. index::
   single: UTC
   single: Coordinated Universal Time
   single: Greenwich Mean Time
```
「`_time-y2kissues`」のほうではなく「`.. index::`」の方の問題なのかな、そのようにみえる。
