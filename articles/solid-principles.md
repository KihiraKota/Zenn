---
title: "SOLID"
emoji: "🧊"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [solid原則]
published: false
---
## はじめに

- **S**ingle Responsibility Principle = 単一責任の原則
- **O**pen Closed Principle = 開放閉鎖の原則
- **L**iskov Substitution Principle = リスコフの置換原則
- **I**nterface Segregation Principle = インターフェース分離の原則
- **D**ependency Inversion Principle = 依存性逆転の原則

クラス設計の5つの原則の頭文字をまとめた **「SOLID」** ですが、ハッキリ言ってかなり分かりにくいので解説します。

## まず押さえておきたいポイント

5つの原則がそれぞれどういうものなのか、という話をする前に、「SOLID」を理解する上でまず押さえておかないといけないポイントが2つあります。

### 「ルール」ではない

1つ目は、「原則」という言葉が使われていますが、これは絶対的に守らなければいけない「ルール」という意味ではない、ということです。

もし仮に、5つの原則に従っていないクラス設計やコードを書いたとしても、イコール致命的な問題がある、ということにはなりません。
ここでいう「原則」は、基本的にはこうした方が良いよ、という「アイディア」や「ノウハウ」と捉えてください。

### 同列のものではない

2つ目は、5つの原則は同列のものではない、ということです。

災害時の「おかし」であれば、「おさない」「かけない」「しゃべらない」はどれも同じレベルで災害時にやってはいけないことを表す同列のものになりますが、「SOLID」の場合は前後や主従といった関係があります。
具体的には以下のような関係になりますので、この順番で解説を進めます。

1. 基本方針: O
1. 小規模な話: S, I
1. 中規模な話: L
1. 大規模な話: D

## 基本方針

### O: 開放閉鎖の原則

> SOFTWARE ENTITIES (CLASSES, MODULES, FUNCTIONS, ETC.) SHOULD BE OPEN FOR EXTENSION, BUT CLOSED FOR MODIFICATION.
>
> 訳: ソフトウェアの構成要素（クラス、モジュール、関数など）は、拡張に対して開かれており、修正に対して閉じられていなければならない。

「開かれている」「閉じられている」という言い回しが分かりにくいですが、要は **機能を拡張するときに、既存のコードを修正しなくてもいいようにしましょう** ということです。

これが「SOLID」全体の基本方針で、他の原則の根底にある考え方です。他の原則はすべてこの基本方針に従って、じゃあ具体的にはどうするべきか、という話をしています。

## 小規模な話

### S: 単一責任の原則

> THERE SHOULD NEVER BE MORE THAN ONE REASON FOR A CLASS TO CHANGE.
> 
> 訳: クラスを変更する理由が複数あってはならない。

どこまでの範囲を1つのクラスにするべきなのか、どういうときはクラスを分けるべきなのか、という個々のクラスの大きさについての話をしています。

意味合いとしては、 **「○○というクラスは××を表す」というシンプルな関係になるようにしましょう** というものです。
これを言い換えると、「○○というクラスの責任範囲は××だけにするべきだ」→「単一責任」という言葉になりますし、「○○というクラスを変更するときは××の内容に変更があったときだけにするべきだ」→「クラスを変更する理由が複数あってはならない」という言葉にもなります。

これが



「責任」や「変更する理由」や

「A」というクラスは「B」


「クラスを変更する理由は1つにしよう」という話です[cite: 1]。変更の理由が1つということは、そのクラスが「何についての責任を持っているか（テーマ・関心事）」がハッキリしているということです[cite: 1]。関係ない理由で巻き込まれて壊れるのを減らせます[cite: 1]。

todo

### I: インターフェース分離の原則

todo

## 中規模な話

### L: リスコフの置換原則

todo

## 大規模な話

### D: 依存性逆転の原則

todo

## まとめ

## 参考資料

- [SRP: The Single Responsibility Principle](https://objectmentor.com/resources/articles/srp.pdf)
- [The Open-Closed Principle](https://objectmentor.com/resources/articles/ocp.pdf)
- [The Liskov Substitution Principle](https://objectmentor.com/resources/articles/lsp.pdf)
- [The Interface Segregation Principle](https://objectmentor.com/resources/articles/isp.pdf)
- [The Dependency Inversion Principle](https://objectmentor.com/resources/articles/dip.pdf)
- [Design Principles and Design Patterns](https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf) (Robert C. Martin, 2000)
- [The Principles of OOD](http://www.butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod) (Uncle Bob, 2005)
- [Getting a SOLID start.](https://sites.google.com/site/unclebobconsultingllc/getting-a-solid-start) (Uncle Bob, 2009)

todo 他にもあるので追加する

---

避難訓練の「おかし」は使えるかも
「S.H.I.E.L.D.」はいまいち

- SOLID の定義
    - 柔軟で、頑丈で、再利用可能なクラスを設計するための5つの原則
        - http://www.butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod をベースにした自作
    - オブジェクト指向で用いられる五つの原則
        - https://ja.wikipedia.org/wiki/SOLID
    - ソフトウェアの保守性と拡張性を高めるための設計指針を5つにまとめたもの
        - https://e-words.jp/w/SOLID%E5%8E%9F%E5%89%87.html
