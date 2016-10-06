[[CPython 翻訳からインラインマークアップの間違いを検出したい]]と似ているが、こっちは場合によっては皆が使えてもいいのかも。

原文と翻訳のハイパーリンクは「差異があってなんぼ」なところがある。翻訳者が気を利かせることなんか普通なので。だから「違う＝NG」とはならないけれど、簡単に識別出来る状態ではありたい。

[[CPython 翻訳からインラインマークアップの間違いを検出したい]]は PO ファイルそのものをみるものだったが、こっちはさすがに rest のハイパーリンクの仕様全部を簡単に網羅するのは結構大変なので、むしろ sphinx に手を入れる形で。ひとまずこれで sphinx にコード貢献するつもりはない(理由は後述)ので「拡張にするか本体にそのまま入れるか」で悩むことなく本体に直接。

builders に以下の「linklist.py」を追加:
```python
# -*- coding: utf-8 -*-
"""
    sphinx.builders.linklist
    ~~~~~~~~~~~~~~~~~~~~~~~~

    Plain-text Sphinx builder.

    :copyright: Copyright 2007-2016 by the Sphinx team, see AUTHORS.
    :license: BSD, see LICENSE for details.
"""

import codecs
from os import path
from collections import defaultdict

from sphinx.builders import Builder
from docutils import nodes


class LinkListBuilder(Builder):
    name = 'linklist'
    allow_parallel = True

    def init(self):
        open(path.join(self.outdir, 'output.txt'), 'w').close()

    def get_target_uri(self, docname, typ=None):
        return ''

    def get_outdated_docs(self):
        return self.env.found_docs

    def prepare_writing(self, docnames):
        return

    def write_doc(self, docname, doctree):
        self.info()

        res = defaultdict(list)
        for node in doctree.traverse(nodes.reference):
            if 'refuri' not in node or not node['refuri']:
                continue
            refuri = node['refuri']
            lineno, rawsource = None, None
            while not lineno:
                lineno, rawsource = node.line, node.rawsource
                node = node.parent
            res[(lineno, rawsource)].append(refuri)

        output = codecs.open(path.join(self.outdir, 'output.txt'), 'a', 'utf-8')
        output.write(u"{}\n{}\n".format(docname, '=' * len(docname)))

        for lineno, rawsource in sorted(res):
            if self.app.config.linklist_showrawsource:
                output.write(
                    u"* pos: {}({})\n\n  * rawsource: {}\n\n".format(
                        docname, lineno, rawsource.replace("\n", " ")))
            else:
                output.write(
                    u"* pos: {}({})\n\n".format(docname, lineno))
            for refuri in sorted(list(set(res[(lineno, rawsource)]))):
                output.write(
                    u"  * uri: '{}'\n\n".format(refuri))

        output.close()

    def finish(self):
        pass


def setup(app):
    app.add_builder(LinkListBuilder)

    app.add_config_value('linklist_showrawsource', True, None)
```
どうも欲しいのが全部取れてるわけでもなさそうだなぁ…。まだやること多そうだ。

これを regist しないといけないので application.py に:
```python
builtin_extensions = (
    'sphinx.builders.applehelp',
    'sphinx.builders.changes',
    #...
    'sphinx.builders.linklist',  # 追加
    #...
```

あとは Makefile に linklist ターゲットを追加するなり `sphinx-build -b linklist` するなり。

結果は `build/linklist/output.txt` に。意味はないけれどフォーマットは rest。こんな:
```rest
library/subprocess
==================
* pos: library/subprocess(10)

  * rawsource: **Source code:** :source:`Lib/subprocess.py`

  * uri: 'https://hg.python.org/cpython/file/3.5/Lib/subprocess.py'

* pos: library/subprocess(26)

  * rawsource: :pep:`324` -- PEP proposing the subprocess module

  * uri: 'https://www.python.org/dev/peps/pep-0324'

* pos: library/subprocess(128)

  * rawsource: Special value that can be used as the *stdin*, *stdout* or *stderr* argument to :class:`Popen` and indicates that the special file :data:`os.devnull` will be used.

  * uri: '#os.devnull'

* pos: library/subprocess(230)

  * rawsource: *args* is required for all calls and should be a string, or a sequence of program arguments. Providing a sequence of arguments is generally preferred, as it allows the module to take care of any required escaping and quoting of arguments (e.g. to permit spaces in file names). If passing a single string, either *shell* must be :const:`True` (see below) or else the string must simply name the program to be executed without specifying any arguments.

  * uri: '#True'

* pos: library/subprocess(238)

  * rawsource: *stdin*, *stdout* and *stderr* specify the executed program's standard input, standard output and standard error file handles, respectively.  Valid values are :data:`PIPE`, :data:`DEVNULL`, an existing file descriptor (a positive integer), an existing file object, and ``None``.  :data:`PIPE` indicates that a new pipe to the child should be created.  :data:`DEVNULL` indicates that the special file :data:`os.devnull` will be used.  With the default settings of ``None``, no redirection will occur; the child's file handles will be inherited from the parent.  Additionally, *stderr* can be :data:`STDOUT`, which indicates that the stderr data from the child process should be captured into the same file handle as for *stdout*.

  * uri: '#os.devnull'

* pos: library/subprocess(256)

  * rawsource: If *universal_newlines* is ``True``, these file objects will be opened as text streams in :term:`universal newlines` mode using the encoding returned by :func:`locale.getpreferredencoding(False) <locale.getpreferredencoding>`.  For *stdin*, line ending characters ``'\n'`` in the input will be converted to the default line separator :data:`os.linesep`.  For *stdout* and *stderr*, all line endings in the output will be converted to ``'\n'``.  For more information see the documentation of the :class:`io.TextIOWrapper` class when the *newline* argument to its constructor is ``None``.

  * uri: '#io.TextIOWrapper'

  * uri: '#locale.getpreferredencoding'

  * uri: '#os.linesep'

  * uri: '#term-universal-newlines'

```

「原文との違いは?」については conf.py の locale 設定をつけ外しして双方で起動して diff を取る、ということ。

つまり「ひとまずこれで sphinx にコード貢献するつもりはない」の意味がまさにこれ。この手作業感を嫌う人にはこのビルダは一ビットの役にも立たぬ、と思うであろうし、「ほんの少しでもチェックを楽出来れば」と満足できる人にはこれでも相当に助かる、という、評価がかなり人によって変わるはずのものだから。だって理想は sphinx 本体が自動で原文との差異を検出して警告でも出してくれること、だもの。

それと出力の形式の柔軟性であるとか、そういったちょっとした要望が膨らみそうであることも考えると、こんな小さなものでも sphinx デベロッパの負担を上げてしまうのは間違いないので。やるならかなり完成度の高いものにしないと。てわけで「ワタシ的にはこれで十分」だけれども「あなた的にはきっとそうではない」、ゆえに、「公式に貢献するつもりはなし」が結論。使いたい人はこっからコピーして使ってくれればいいし、あるいは本気で sphinx チームに貢献しようと思う人は、是非貢献して欲しい。

## メモ1
sphinx に何か問題がありそう? 以下原文と翻訳の対応:
```
For now, all we want to be able to do is to create new :class:`Noddy` objects. To enable object creation, we have to provide a :c:member:`~PyTypeObject.tp_new` implementation. In this case, we can just use the default implementation provided by the API function :c:func:`PyType_GenericNew`. We'd like to just assign this to the :c:member:`~PyTypeObject.tp_new` slot, but we can't, for portability sake, On some platforms or compilers, we can't statically initialize a structure member with a function defined in another C module, so, instead, we'll assign the :c:member:`~PyTypeObject.tp_new` slot in the module initialization function just before calling :c:func:`PyType_Ready`::
```

```
とりあえずやりたいのは、この :class:`Noddy` オブジェクトを新しく作れるようにすることです。オブジェクトの作成を許可するには、 :c:member:`~PyTypeObject.tp_new` の実装を提供する必要があります。今回は、 API 関数によって提供されるデフォルトの実装 :c:func:`PyType_GenericNew` を使うだけにしましょう。これを単に :c:member:`~PyTypeObject.tp_new` スロットに代入すればよいのですが、これは互換上の理由からできません。プラットフォームやコンパイラによっては、構造体メンバの初期化に別の場所で定義されている C の関数を代入することはできないのです。なので、この :c:member:`~PyTypeObject.tp_new` の値はモジュール初期化用の関数で代入します。 :c:func:`PyType_Ready` を呼ぶ直前です::
```

この最後の :c:func:`PyType_Ready` をどうも i18n で拾えていない模様。(PyType_Ready の元の方の問題かもしれないので、だとすれば sphinx ではなく CPython 翻訳の問題。)

## メモ2
FAQ/extending に原文では :c:func:`PyListSize` を指している箇所がある(これは原文の誤り)。翻訳では正しく :c:func:`PyList_Size` を指している。これは本家に言うべきだろう。

## メモ3
原文:
```
A new type called :class:`~types.CoroutineType`, which is used for :term:`coroutine` objects created by :keyword:`async def` functions. (Contributed by Yury Selivanov in :issue:`24400`.)
```

翻訳:
```
新たに型 :class:`~types.CoroutineType` が追加されました。
:keyword:`async def` 関数で作られた :term:`coroutine` オブジェクトに使われます。
(Contributed by Yury Selivanov in :issue:`24400`.)
```

この状態で「(Contributed by」部分が丸ごと消えてしまった。「(Contributed by」部分の前の改行を取り払ってみて、これで直るようなら多分 sphinx i18n が何かおかしい。穴が開くほど眺めてみても、上の翻訳に間違いがあるようにはみえない、ので、改行と関係なくても sphinx の問題という気はするけれど、改行有無で振る舞いが変わるのと変わらないのとでは若干性質が違うので、ちょっと様子見。

<s>…というかここ、CPython 固有の拡張を使ってるんだった。そっちを見てからだな。</s>
「改行+空白」がマズい、ということがわかった。sphinx に罪があるのかどうかはちょっと微妙。ただこれを検出することはむつかしくはないので、とりあえず検出スクリプトを書いてチマチマ直そう。

# メモ4
sphinx に対する要望、になるだろう、これは。
```
:term:` テキストエンコーディング <text encoding>`
```
これが「間違いである」とするのはちょっとキビシイのではないか。(バックチックの次の先頭空白が余計。)「`<>`」内の空白に繊細なのは正しいと思うがこれは「タイトル」(ラベル)なので。

言えば直してくれそうな気がする。(ただし CPython 翻訳では直してしまった。)

