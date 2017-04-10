文間類似度はSemEvalのTask1で行われている。
まず全体像をつかむために以下の論文を読む。
* [SemEval-2016 Task 1: Semantic Textual Similarity, Monolingual and Cross-Lingual Evaluation](https://aclweb.org/anthology/S/S16/S16-1081.pdf)

具体的な手法については以下の論文を調査してみる。
* [Word Mover's Distance](http://mkusner.github.io/publications/WMD.pdf)
* [TF-KLD](http://www.cc.gatech.edu/~jeisenst/papers/ji-emnlp-2013.pdf)

[Quora](https://www.quora.com/What-is-the-state-of-the-art-in-calculating-similarity-between-sentences)によるとこの2つが有望そう。ただし、TF-KLDの方は評価が一つのデータセットでしか行われていない。

State-of-the-artな結果については [aclweb](https://aclweb.org/aclwiki/index.php?title=Paraphrase_Identification_(State_of_the_art)) に一覧で表示されているので参考にする。

# SemEval-2016 Task 1
タスクの概要
データセットの作成基準
評価手法
評価結果。どの手法が優れていたのか？

# Word Mover's Distance
# TF-KLD