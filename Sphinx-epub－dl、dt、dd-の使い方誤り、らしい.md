* ERROR(RSC-005):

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

ePUB バリデータだけでなく [W3C の Markup Validation Service](https://validator.w3.org/nu/) でもエラーとなる。「The &lt;dl&gt; tag is used in conjunction with &lt;dt&gt; (defines terms/names) and &lt;dd&gt; (describes each term/name).」以外の使い方で拒絶されている。(おそらく 4.01 だろうとなんだろうとエラー。)

```html
<dl>
  <dt>Coffee</dt>
  <dd>Black hot drink</dd>
  <dt>Milk</dt>
  <dd>White cold drink</dd>
</dl>
```
が本来の使い方で、dt と dd が対をなしていないことで叱られている、のかな?

* 問題のコードを吐き出している該当箇所を特定出来ていない。
* 仮に特定出来て修正できたとしても、レイアウトの検討し直し・クロスブラウザ問題の考慮、などやるべきこと多い。

というよりそれ以前に「同じ目的のレイアウトをするのにどう書けばいいのか」、いい案が浮かんでない。単純に ul にしてはダメ? ul にする場合は css を改造しないと。
***
**2016-09-29追記:**
Sphinx 1.5a1 でこの問題は消えた。公式の 1.5 ではこれは発生しないものと思われる。(1.5a1 には html5 ビルダは含まれないため、これ自身で独立した FIX の模様。)

改造はやはり ul～li に変更されている:

```html
  <td style="width: 33%; vertical-align: top;"><ul>
      <li><a href="library/re.xhtml#re.A">A (in module re)</a>
</li></li>
```

あれ? これ、別の問題に変わってる? 2度 li を閉じてるのはオカシイ。[W3C の Markup Validation Service](https://validator.w3.org/nu/) ではやっぱり叱られる。
***
**2016-09-29 19:30**
sphinx/themes/basic/genindex-single.html の誤りと思われる:
```html
<table style="width: 100%" class="indextable"><tr>
  {%- for column in entries|slice(2) if column %}
  <td style="width: 33%; vertical-align: top;"><ul>
    {%- for entryname, (links, subitems, _) in column %}
      <li>{{ indexentries(entryname, links) }}</li>
      {%- if subitems %}
      <ul>
      {%- for subentryname, subentrylinks in subitems %}
        <li>{{ indexentries(subentryname, subentrylinks) }}</li>
      {%- endfor %}
      </ul>
      {%- endif -%}</li>  <!-- この </li> が余計? かな? -->
    {%- endfor %}
  </ul></td>
  {%- endfor %}
</tr></table>
```
