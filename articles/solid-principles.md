---
title: "SOLID" # SOLIDがよく分からない？とりあえずこれを読め！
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

オブジェクト指向設計の5つの原則の頭文字をまとめた **「SOLID」** ですが、ハッキリ言ってかなり分かりにくいので、解説します。

## まず押さえておきたいポイント

5つの原則がそれぞれどういうものなのか、という話をする前に、「SOLID」を理解する上でまず押さえておかないといけないポイントが2つあります。

### 「ルール」ではない

1つ目は、「原則」という言葉が使われているが、これは絶対的に守らなければいけない「ルール」という意味ではない、ということです。

もし仮に、5つの原則に従っていない設計やコードを書いたとしても、イコール致命的な問題がある、ということにはなりません。
ここでいう「原則」は、基本的にはこうした方が良いよ、という「アイディア」や「ノウハウ」と捉えてください。

### 同列のものではない

2つ目は、5つの原則は同列のものではない、ということです。

避難訓練の「おかし」であれば、「おさない」「かけない」「しゃべらない」はどれも災害時に同じレベルでやってはいけないことを表す同列のものになりますが、「SOLID」の場合は前後や主従といった関係があります。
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

「開かれている」「閉じられている」という言い回しが分かりにくいですが、要は **機能の拡張をするときに、既存のコードを修正しなくてもいいようにしましょう** ということです。

ここでいう「機能の拡張」というのは、できることの種類を増やす、という意味です。
たとえば、○○の場合は××をするようにする、○○の他に××も使えるようにする、といったものが「機能の拡張」にあたります。

これが「SOLID」全体の基本方針で、他の原則の根底にある考え方です。他の原則はすべてこの基本方針に従って、じゃあ具体的にはどうするべきか、という話をしています。

## 小規模な話

### S: 単一責任の原則

> THERE SHOULD NEVER BE MORE THAN ONE REASON FOR A CLASS TO CHANGE.
> 
> 訳: クラスを変更する理由が複数あってはならない。

どこまでの範囲を1つのクラスにするべきなのか、どういうときはクラスを分けるべきなのか、という個々のクラスの大きさについての話をしています。

意味合いとしては、 **「○○というクラスは××を表す」というシンプルな関係になるようにしましょう** というものです。
これを言い換えると、「○○というクラスの責任範囲は××だけにするべきだ」→「単一責任」という言葉になりますし、「○○というクラスを変更するときは××の内容に変更があったときだけにするべきだ」→「クラスを変更する理由が複数あってはならない」という言葉にもなります。

機能を拡張するときに既存のコードを修正しなくてもいいようにするためには、「○○というクラスは××を表す」というシンプルな関係になるようにして、機能の拡張に関係のあるコードと関係のないコードが1つのクラスに混ざらないようにしましょう、ということです。

### I: インターフェース分離の原則

> CLIENTS SHOULD NOT BE FORCED TO DEPEND UPON INTERFACES THAT THEY DO NOT USE.
> 
> 訳: クライアントは、使用しないインターフェースに依存することを強制されるべきではない。

どこまでの範囲を1つのインターフェースにするべきなのか、どういうときはインターフェースを分けるべきなのか、という個々のインターフェースの大きさについての話をしています。

原文を少し補足すると、「インターフェースの利用者は、使用しないインターフェースのメソッドに依存することを強制されるべきではない。」となり、意味合いとしては、 **利用者が使わないメソッドをインターフェースに持たせないようにしましょう** というものです。

○○という利用者はメソッドAを使用するが、メソッドBは使用しない。××という利用者はメソッドAを使用しないが、メソッドBは使用する。
もしこのようなことになっているのなら、そのインターフェースには別の機能が混ざっているはずです。機能を拡張するときに既存のコードを修正しなくてもいいように、そういうときはインターフェースを分けて、機能の拡張に関係のあるコードと関係のないコードが混ざらないようにしましょう、ということです。

## 中規模な話

### L: リスコフの置換原則

> FUNCTIONS THAT USE POINTERS OR REFERENCES TO BASE CLASSES MUST BE ABLE TO USE OBJECTS OF DERIVED CLASSES WITHOUT KNOWING IT.
> 
> 訳: 基底クラスへのポインタや参照を使用する関数は、それを知ることなく派生クラスのオブジェクトを使用できなければならない。

クラスやインターフェースの利用者と、派生クラスや実装クラスとの関係性についての話をしています。

意味合いとしては、 **基底クラス(or インターフェース)のことだけを知っていれば、派生クラス(or 実装クラス)のことを知らなくても使えるようにしましょう** というものです。

![リスコフの置換原則](/images/solid-principles-l.png)

利用者と派生クラスや実装クラスとの関係性がこのような形になっていれば、新しい派生クラスや実装クラスを作ってインスタンスを置き換えるだけで、既存のコードを修正しなくても機能の拡張ができるようになる、ということです。

## 大規模な話

### D: 依存性逆転の原則

> A. HIGH LEVEL MODULES SHOULD NOT DEPEND UPON LOW LEVEL MODULES. BOTH SHOULD DEPEND UPON ABSTRACTIONS.
> B. ABSTRACTIONS SHOULD NOT DEPEND UPON DETAILS. DETAILS SHOULD DEPEND UPON ABSTRACTIONS.
> 
> 訳:
> A. 上位モジュールは下位モジュールに依存すべきではない。両者は抽象に依存すべきである。
> B. 抽象は詳細に依存すべきではない。詳細は抽象に依存すべきである。

アプリケーションのアーキテクチャについての話をしています。

まず、この原則は古典的な「3層アーキテクチャ」を前提にしているので、いくつかの用語を整理します。
初めに、前提にしている「3層アーキテクチャ」の「層」は、「物理的な層 (tier)」ではなく、「論理的な層 (layer)」の方です。
次に、3つの層をどのように呼ぶのかは人によって異なるため、本記事では下記の呼び方で統一します。

- 上段の層: UI層
- 中段の層: ドメイン層
- 下段の層: インフラ層

以上のことを踏まえた上でのこの原則の意味合いは、 **ドメイン層がインフラ層に依存するのではなく、インフラ層がドメイン層に依存するようにしましょう** というものです。

#### 逆転前

![依存性逆転の原則 逆転前](/images/solid-principles-d1.png)

古典的な3層アーキテクチャでは、UI層がドメイン層に依存し、ドメイン層がインフラ層に依存する、という関係になります。

1. アプリケーションの利用者がUI層に対して「○○というユーザーを作成したい」という操作をする
1. UI層がドメイン層の「ユーザーを作成する」の処理を呼び出す
1. ドメイン層の「ユーザーを作成する」がインフラ層の「MySqlService」に保存するデータを渡す
1. インフラ層の「MySqlService」がMySQLのDBにデータを保存する

これは上記のような処理の流れと依存の向きが一致した関係になるのですが、もしここでユーザーのデータの保存先をMySQLからPostgreSQLに切り替える場合、インフラ層の「PostgreSqlService」に合わせてドメイン層の「ユーザーを作成する」のコードも修正する必要があります。

#### 逆転後

![依存性逆転の原則 逆転後](/images/solid-principles-d2.png)

この問題は、ユーザーを何らかの方法で保存する、という抽象的なインターフェース「UserRepository」を用意することで解決できます。
データの保存先がMySQLの場合は「MySQL版UserRepository」、PostgreSQLの場合は「PostgreSQL版UserRepository」に置き換わるが、どちらの場合でもドメイン層の「ユーザーを作成する」は同じようにユーザーを保存することができる。このような状態になっていれば、データの保存先が切り替わってもドメイン層の「ユーザーを作成する」のコードを修正する必要はありません。

このことを「○○は××があることを知っている」という「依存」の関係で見ると、ドメイン層の「ユーザーを作成する」はドメイン層の「UserRepository」のことは知っているが、インフラ層の「MySQL版UserRepository」や「PostgreSQL版UserRepository」のことは知らない。インフラ層の「MySQL版UserRepository」と「PostgreSQL版UserRepository」はドメイン層の「UserRepository」のことを知っている、ということになります。これが「ドメイン層がインフラ層に依存するのではなく、インフラ層がドメイン層に依存する」という関係です。

データの保存先をMySQLからPostgreSQLに切り替える、という例でここまで話を進めてきましたが、MySQLにもPostgreSQLにもデータを保存できるようにする、という意味で、これも機能の拡張にあたります。
アプリケーションのアーキテクチャがこのような形になっていれば、インフラ層の実装クラスを作るだけで、ドメイン層の既存のコードを修正しなくても機能の拡張ができるようになる、ということです。

## まとめ

todo 全体のまとめ

## 参考資料

- [SRP: The Single Responsibility Principle](https://objectmentor.com/resources/articles/srp.pdf)
- [The Open-Closed Principle](https://objectmentor.com/resources/articles/ocp.pdf)
- [The Liskov Substitution Principle](https://objectmentor.com/resources/articles/lsp.pdf)
- [The Interface Segregation Principle](https://objectmentor.com/resources/articles/isp.pdf)
- [The Dependency Inversion Principle](https://objectmentor.com/resources/articles/dip.pdf)
- [Design Principles and Design Patterns](https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf) (Robert C. Martin, 2000)
- [The Principles of OOD](http://www.butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod) (Uncle Bob, 2005)
- [Getting a SOLID start.](https://sites.google.com/site/unclebobconsultingllc/getting-a-solid-start) (Uncle Bob, 2009)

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
