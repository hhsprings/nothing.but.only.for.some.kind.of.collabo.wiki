
たまにワタシ個人が気が向いたらチェック、としたいがメモしておくいい場所がないのでここで、というだけのシロモノ。そして「たまに使えればいい」だけなので OSS として公開するぜ、などという、という目標も一切なし。(永遠にこのまま。)

# 間違わないでね
「翻訳時のインラインマークアップの間違い」は、epub 3 バリデーションで問題を起こしうるというただ一点を除けば「決して致命傷ではない」ことを忘れずに。多くの場合は「読みにくくなる」(見えるべきでないテキストが見える/装飾されない)、または「使いにくくなる」(リンクが機能しない)という問題となるが、「死にゃあしない」。のでチェックで問題を見つけたからといって「このやろてめ死ねやこら」とか思ったらいかんし、がちがちにチェックを試みようともしないこと。

また、問題となりうる誤りの種類はバリエーションがあるが、あらゆるチェックを試みようとすればするほど「狼少年」に陥るので注意が必要である。たとえば「原文のマークアップと翻訳のマークアップの整合性」を考えたいとする。これはまったく不可能というわけではないが、そもそも「翻訳」というものの性質を考えてもみて欲しい。たとえばマークアップがリンクターゲットだとして、「原文が英語版 wikipedia を指しているけれども翻訳は日本語版 wikipedia を指す」。これは NG? 訳注はどうする。原文が間違っているものを翻訳だけで直して何が悪い。また、原文が emph で強調している箇所を strong で強調して何が悪い。

いずれにしてもどんな機械的なチェックがあろうとも、「人間による精度の良い目視によるチェック」が必要。ましてや自動修正なんぞもってのほか。

というわけで、続く節で「オレ的メモ」としてコードを貼り付けるけれど、「人間による精度の良い目視によるチェックが絶対に必要」という考えにまったくピンと来ないならば、お願いだからこのコードは絶対に使わないで。(そもそもそれを理解出来ないようではエンジニアとして色んな意味で失格。)

# インラインマークアップの前後に適切な区切り文字が入ってるかチェック(最小限)
正規表現だけで頑張ろうともしてみたがやっぱり大変なので、pygments の lexer を再利用:
```python
# -*- coding: utf-8 -*-

# pygments と sphinx の lexing が少し違うことを逆手に取ったチェックである。
# pygments のほうが「緩い」のでインラインマークアップとして検知出来るものが、
# sphinx では適切な区切り文字が抜けているとインラインマークアップとして扱わない。
# sphinx が pygments 並にゆるくなればいいではないか、とはワタシは思わない。
# なんでって、「読みにくい」と思わん? これ:
#   これは:func:`hoge`なので*ハゲ*であるからして**ひでぶ**な``#!sh``。
# ソースとしても読みやすい方がいいでしょーよ。つまり
#   これは :func:`hoge` なので *ハゲ* であるからして **ひでぶ** な ``#!sh``。
#
from pygments import lex
from pygments.lexers import get_lexer_by_name
from pygments.token import Token
from unicodedata import category

lexer_cls = get_lexer_by_name("reStructuredText")

def _check_minimal(toks):
    # TODO: pygments の lexer に手を入れる必要あり。「*\*object*」の判断を誤っている。
    # (ので Token.Generic.Emph を入れたいが入れれない。余力あったら pygments 側に PR あげよう。)
    errors = []

    targs = (Token.Name.Attribute, Token.Name.Variable, Token.Generic.Strong)
    orig_toks = list(toks)
    pend = None
    toks = []
    # 結構いやらしい lexer だ…。 `` をくっつけたりばらしたりしちゃう。直したいなぁ…。
    for (tok, s) in orig_toks:
        if not pend and s == '`':
            pend = s
        elif pend and s == '`':
            toks.append((tok, '``'))
            pend = None
        else:
            toks.append((tok, s))

    def _last_nonsep(s_):
        return s_ and category(s_[-1])[0] not in ("P", "Z", "C")
    def _first_nonsep(s_):
        return s_ and category(s_[0])[0] not in ("P", "Z", "C")

    for i, (tok, s) in enumerate(toks[1:]):
        p_tok, p_s = toks[i]
        if p_tok == Token.Text and tok in targs:
            if _last_nonsep(p_s):
                errors.append(u"".join((p_s, s)))
                break
        elif tok == Token.Text and p_tok in targs:
            if _first_nonsep(s):
                errors.append(u"".join((p_s, s)))
                break
    # check 2
    stack = []
    for i, (tok, s) in enumerate(toks):
        if not stack and tok == Token.Literal.String and s == "``":
            if i > 0:
                p_tok, p_s = toks[i - 1]
                if _last_nonsep(p_s):
                    errors.append(u"".join((p_s, s)))
                    break
            stack.append((tok, s))
        elif stack and tok == Token.Literal.String and (stack[0][1] == s):
            if i < len(toks) - 1:
                n_tok, n_s = toks[i + 1]
                if _first_nonsep(n_s):
                    errors.append(u"".join((stack[0][1], stack[1][1], s)))
                    break
            stack = []
        elif stack:
            stack.append((tok, s))

    #if stack:
    #    print(stack)

    #if errors:
    #    print(toks)
    #    print(" /// ".join(errors))
    return errors or stack


def check(pofn):
    import polib

    po = polib.pofile(pofn)
    for ent in po:
        if not ent.msgstr.strip():
            continue

        loc = "{}:{}".format(pofn, ent.linenum)

        s1 = ent.msgid.rstrip().replace("\n", " ")
        s2 = ent.msgstr.rstrip().replace("\n", " ")
        errors = _check_minimal(lex(s2, lexer_cls))
        if errors:
            print(u"- [ ] {}\n```\n{}\n\n{}\n```\n\n".format(
                    loc, s1, s2))


if __name__ == '__main__':
    import os
    import sys
    from os import path
    from fnmatch import fnmatch
    import codecs
    sys.stdout = codecs.getwriter('utf-8')(sys.stdout)

    for root, dirs, files in os.walk("ja"):
        for fn in files:
            if fnmatch(fn, "*.po"):
                src = path.join(root, fn).replace("\\", "/")
                check(src)
```
あんましマジメに書く気がないのでかなり滅茶苦茶。気にすんな。(つーか気にする人は自分で書けばよろしい。)
