# 2016-10-07
本日時点 sphinx の HEAD + 渋川さんの html5 対応、をローカルにマージし、また、sphinx でまだ未対応の問題をローカルで直し、かつ、CPython 原文の問題もローカルに修正のうえで(CPython ドキュメント原文の) epub 3 生成。epubchecker は全てパス。

* [Python.epub](https://drive.google.com/open?id=0BxeC8fgTf_eGYzcwaGhqc3BXS3c)
* [電書ラボチェッカー結果](https://drive.google.com/open?id=0BxeC8fgTf_eGSTZENGhVTlNjbzQ)

電書ラボチェッカーはタイムアウトの問題で成功はしなかったが、サポートに問い合わせてみたら、チェック結果が残っていたらしく、結果を送ってくれた。

電書ラボチェッカーの結果の解釈と措置はこれから考える。少なくとも「今の sphinx でも措置可/不可」の色分けが必要。次にもちろん「措置が必要かどうか」の色分けも必要。

***
* 表紙情報:
  * epub ビルダの `config.epub_cover` に `image, html_tmpl` をセットする。
