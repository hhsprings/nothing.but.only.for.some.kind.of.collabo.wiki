1. conf.py への追加記述。epub3_description は 1.5 で epub_description にリネームされた。
2. whatsnew/2.6.rst に一箇所だけある invalid URI の fix。
3. tools/templates/download.html の &lt;tt&gt; を直す。code、でもいい気がしてきた。面倒だし。
4. tools/templates/indexcontent.html の align、width をスタイルに追い出す。→ [sphinx の措置](https://github.com/sphinx-doc/sphinx/commit/9719a4cb211cfb2c02b27d966d948228766d310d)に倣う。(defindex.html は削除されてしまったので、「仮措置」としては複製。sphinx 1.0 以降のテンプレートの書き方で抜本的に改造してしまうのが吉ではある。)
5. tools/templates/indexcontent.html が search.xhtml 生成に依存している件については、CPython での措置になるかもしれない。
  * `{% if not embedded %} ... {% endif %}` で囲む。- 2016-10-01。
    * これ、「download」関係もそうかもしれない。全部みてみないとわからないが、本家がそこまで気を回してない可能性もある。
6. **2016-09-30 20:45** 書き忘れていた。latex 関連のオプションが変更になっているので、conf.py と Makefile に手を入れる必要がある(まだ DeprecatedWarning だがいずれにせよやらなければならなくはなる)。→ Makefile に書いてある方は、「維持するなら」 `-D latex_elements.papersize`。
7. とにかく翻訳のインラインマークアップに適切に空白が入れられていない箇所を根絶する。全てが epub バリデーションエラーを引き起こすわけではないが、潰したほうがいい。 - 2016-10-01。

最初のヤツがタイミングを見計らわないとヘンなことになるので、少し様子をみてから CPython 本家にあげよう。(翻訳プロジェクトに先にあげてしまいたい気もする。)
***
**2016-09-30 19:10**
自分では仮でも修正できない[ul→span→li](https://github.com/hhsprings/nothing.but.only.for.some.kind.of.collabo/wiki/Sphinx-epub%EF%BC%8Dul%E2%86%92span%E2%86%92li)は仮で rst で ..index:: を消してしまい、その他は仮措置を全部入れてみて、バリデータのエラーをゼロ件には出来た。[Google Drive に置いておく](https://drive.google.com/drive/folders/0BxeC8fgTf_eGUWx3V09OOU9QRXM)。

ただ、エラーゼロ件になれば Google Play Books で読めるのかと期待していたがこれはダメ。何か別の原因があるらしい。また、EMS Epub Reader の状況も改善せず。

<s>妙なスクロールエフェクトだけがウリなのかと思ってたが [Magic Scroll](http://www.magicscroll.net/) のフルスクリーンモードが使いやすいことを今更ながら知る。Magic Scroll はこの epub 3 出力、快調。もともと読めてたのかな、これは。</s>←気のせい。すぐにスペースキー効かなくなったりするし、どうもコードブロックのレンダリングがおかしい。

**2016-09-30 21:20**
Google 検索での順位がかなり低いために気付かなかったが、[ConTenDoビューア](http://contendo.jp/Viewer/Pc)というビューワがあり、これがまさに「バリデータで全部 OK になっていないと読めないビューワ」だったことを知った。ので [Google Drive に置いたヤツ](https://drive.google.com/drive/folders/0BxeC8fgTf_eGUWx3V09OOU9QRXM) は問題なく読めて、措置しなかったものは読めない。よしよし、素晴らしい。

[ConTenDoビューア](http://contendo.jp/Viewer/Pc)は本来は「コンテン堂モール内で購入」したものを読むためのもの、らしいが、そうでないものも読める。ビューワとしての印象は良い。読みやすいし、操作性も悪くない。マウスホイールが使えないのはツラいけど。ただし、ハングアップのような事象を経験した。
