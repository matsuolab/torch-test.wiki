## Torch7の特徴
### 思想
1. 数々のアルゴリズムの実装が用意
2. 拡張が簡単（他のライブラリをつなげるのも簡単）
プラットフォームとして機能している？fbcunnなど企業独自のライブラリの開発と公開も進みやすい？
3. 高速
Cへのインタフェースの提供。lua（luagit）が早い。

> The goal of Torch is to have maximum flexibility and speed in building your scientific algorithms while making the process extremely simple.  
> http://torch.ch/ より引用

> With Torch7, we aim at providing a framework with three main advantages: (1) it should ease the
development of numerical algorithms, (2) it should be easily extended (including the use of other
libraries), and (3) it should be fast.
> Torch7: A Matlab-like Environment for Machine Learningより引用

### 実装面
1. Luaをベースに実装されている（LuaGit)  
[Implementing Neural Networks Efficiently](http://ronan.collobert.com/pub/matos/2012_implementingnn_springer.pdf)のFig1が解りやすい  

2. 多くのコミュニティや企業が参加して開発が進んでいる (Facebook, Google, Twitter, NYU, IDIAP)  
[fbcunn](https://github.com/facebook/fbcunn)  
[fbcunn論文](http://arxiv.org/pdf/1412.7580v3.pdf)  

### Torch上で実装されている研究
#### NIPS 2014
* [Joint Training of a Convolutional Network and a
Graphical Model for Human Pose Estimation](http://papers.nips.cc/paper/5573-joint-training-of-a-convolutional-network-and-a-graphical-model-for-human-pose-estimation.pdf)
#### Arxiv
[fbcunn論文](http://arxiv.org/pdf/1412.7580v3.pdf)  

### 参考
* [Torch7: A Matlab-like Environment for Machine Learning](http://cs.nyu.edu/~koray/files/2011_torch7_nipsw.pdf)<-おそらく初出論文
* [Implementing Neural Networks Efficiently](http://ronan.collobert.com/pub/matos/2012_implementingnn_springer.pdf) <-メイン開発者の Ronan Collobert 氏による Torch7 の解説です．ソフトウェア全体のアーキテクチャや， Lua を採用した理由，実際のパフォーマンスなどがまとめられています，
* [Torch公式](http://torch.ch/)
* [Torchのわかりにくい話](http://ultraist.hatenablog.com/entry/2015/01/30/221102)
* [Torch7でお手軽ニューラルネットワーク](http://conditional.github.io/blog/2013/12/07/an-introduction-to-torch7/)