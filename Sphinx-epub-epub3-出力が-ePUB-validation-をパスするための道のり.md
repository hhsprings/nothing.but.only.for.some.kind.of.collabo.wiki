たぶん長い道のり。- 2016/09/29追記: Sphinx 1.5 で状況が劇的に変わる可能性あり。html5 ビルダが用意されつつあるらしい。

* [[動機と現状|Sphinx epub－動機と現状]]
* [[容易に解決出来そうなもの|Sphinx epub－容易に解決出来そうなもの]] - ほぼ解決? (実体参照についての [issue](https://github.com/sphinx-doc/sphinx/issues/2985)。)
* 問題点は明らかだが安直には直せない
 * [[dl、dt、dd の使い方誤り、らしい|Sphinx epub－dl、dt、dd の使い方誤り、らしい]] - [解決するだろう(1.5 or 1.6で)](https://github.com/sphinx-doc/sphinx/issues/2984)
 * [[table の frame, rules 属性|Sphinx epub－table の frame, rules 属性]] - 解決(1.5 or 1.6で)
 * [[colgroup に包まれていない col|Sphinx epub－colgroup に包まれていない col]] - 解決(1.5 or 1.6で)
 * [[width, align, valign, cellpadding, cellspacing|Sphinx epub－width, align, valign, cellpadding, cellspacing]] - [解決するだろう (1.5 or 1.6で)](https://github.com/sphinx-doc/sphinx/issues/2986)
 * [[ul→span→li|Sphinx epub－ul→span→li]] - [解決しそう](https://github.com/sphinx-doc/sphinx/issues/2987)。
* [[Fragment identifier is not defined|Sphinx epub－Fragment identifier is not defined]] - [sphinx での措置となる](https://github.com/sphinx-doc/sphinx/issues/3000)
* [[Referenced resource could not be found|Sphinx epub－Referenced resource could not be found]] - [CPython template に手を入れる](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!topic/sphinx-users-jp/G5DxNU_Aes0)
* [[Found a reference to a resource that is not a spine item|Sphinx epub－Found a reference to a resource that is not a spine item]] - 解決(1.5 or 1.6で)

***
**2016-09-30 17:20** Sphinx の問題と思われるものについては全て洗い出しと報告はした。あとは CPython ドキュメントでの措置が必要なものがいくつかあるので、これを整理しておく。→ [[CPython の方で措置しなければならないもの|Sphinx epub－CPython の方で措置しなければならないもの]]
***
[[sphinxのほうのissuesメモ|Sphinx epub－sphinxのほうのissuesメモ]]
***
[[CPython で生成した epub 3 現物|Sphinx epub－CPython で生成した epub 3 現物]]
