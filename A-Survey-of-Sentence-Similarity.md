文間類似度はSemEvalのTask1で行われている。
まず全体像をつかむために以下の論文を読む。
* [SemEval-2016 Task 1: Semantic Textual Similarity, Monolingual and Cross-Lingual Evaluation](https://aclweb.org/anthology/S/S16/S16-1081.pdf)

具体的な手法については以下の論文を調査してみる。
* [Word Mover's Distance](http://mkusner.github.io/publications/WMD.pdf)
* [TF-KLD](http://www.cc.gatech.edu/~jeisenst/papers/ji-emnlp-2013.pdf)

[Quora](https://www.quora.com/What-is-the-state-of-the-art-in-calculating-similarity-between-sentences)によるとこの2つが有望そう。ただし、TF-KLDの方は評価が一つのデータセットでしか行われていない。

State-of-the-artな結果については [aclweb](https://aclweb.org/aclwiki/index.php?title=Paraphrase_Identification_(State_of_the_art)) に一覧で表示されているので参考にする。

# SemEval-2016 Task 1
SemEvalのTask1は英語の文間の類似度を求めるタスクを扱っている。具体的なドメインとしては4つある。
* Plagiarism Detection(盗作検知)
* Post-Edited Machine Translation
* Question-Answering(質問応答)
* News Article Headlines(記事のヘッダ)

学習用データセットには6段階のラベルが付いており、0は全く類似していない、5が完全に同じ内容としている。
評価データセットはクラウドソーシングを使って作っている。
評価は人間が付与したラベルとの間でピアソンの相関係数を使って行われている。

# Word Mover's Distance
以下でわかりやすく解説してくれている
* http://yubessy.hatenablog.com/entry/2017/01/10/122737

Python実装
* http://vene.ro/blog/word-movers-distance-in-python.html

# TF-KLD