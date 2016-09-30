1. conf.py への追加記述。epub3_description は epub_description にリネームされる予定。
2. whatsnew/2.6.rst に一箇所だけある invalid URI の fix。
3. tools/templates/download.html から &gt;tt&lt; を追い出す。code、でもいい気がしてきた。面倒だし。
4. tools/templates/indexcontent.html の align、width をスタイルに追い出す。
5. tools/templates/indexcontent.html が search.xhtml 生成に依存している件については、CPython での措置になるかもしれない。

最初のヤツがタイミングを見計らわないとヘンなことになるので、少し様子をみてから CPython 本家にあげよう。(翻訳プロジェクトに先にあげてしまいたい気もする。)
