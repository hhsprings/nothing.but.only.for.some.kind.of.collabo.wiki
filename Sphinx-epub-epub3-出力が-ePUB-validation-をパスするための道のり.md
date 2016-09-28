たぶん長い道のり。(このページを偶然引き当ててしまった方へ注意。まだ書き始めたばかり、です。1% も書けてない、まだ。)

* [[動機と現状|Sphinx epub epub3 出力が ePUB validation をパスするための道のり－動機と現状]]
* [[容易に解決出来そうなもの|Sphinx epub epub3 出力が ePUB validation をパスするための道のり－容易に解決出来そうなもの]]
* [[未整理(調査中)|Sphinx epub epub3 出力が ePUB validation をパスするための道のり－未整理]]

# 問題点は明らかだが安直には直せないもの #

## dl、dt/dd の使い方誤り、らしい ##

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
