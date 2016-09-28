たぶん長い道のり。

# 動機と現状 #

Sphinx が生成する ePub を扱えるビューワを増やしたい。あわよくば、Google Play Books など「need to pass the strict ePub validation requirements」なビューワが扱えるようにしたい。

CPython 3.5.2 公式ドキュメント(原文)に対して epub3 ビルダで生成した ePub:

* Google Play Books では読めない。
* Chrome 拡張の Readium では「読める」が以下のエラーが毎ページに出力される:

    This page contains the following errors:

    error on line 566 at column 11: Entity 'copy' not defined

    Below is a rendering of the page up to the first error.

* Chrome 拡張の EMS Epub Reader では読めていない(エラーとは言われていないようだが真っ白ページ)
*  [IDPF の [epubcheck](https://github.com/IDPF/epubcheck/releases) にかけると、11743 件のエラー。

# STEP1: Entity 'xxx' not defined 問題 #
ひとまずこの問題の解決だけはすぐに出来そう。

