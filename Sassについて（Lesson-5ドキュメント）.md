# Sassを使ってcssを効率よく記述しよう

Lesson 5では `Sass` というメタ言語を使って、cssを効率よく書く方法を学びます。  
読み方は Sass（さす | さーす）。拡張子は `.sass` もしくは `.scss` です。以下では一般的によく使用される `.scss` で解説します。  
[Sassの公式ページ](https://sass-lang.com/)

## なんでSassを使うの？

Sassにはcssを入れ子にできたり、変数を使用できたり、一言では書ききれないほどたくさん便利な機能があります。  
というか現在、大規模サイトでメタ言語（Sass -> css のように、他の言語を構築するための言語。）を使用せずに生のcssを書いていくことはまずありえません。

### Sassを使うための手順

Sassは*cssのように直接ブラウザが読み取ってくれません。* そこで、コンパイル（Sassをcssに変換する作業）が必要となります。  
本来は開発環境を構築して実装を行いますが、本レッスンではVS Codeのプラグイン [Live Sass Compile](https://marketplace.visualstudio.com/items?itemName=ritwickdey.live-sass) を利用します。  

[VSCodeでSassをコンパイルする方法とオプションの設定方法](https://chot.design/sass/0a971af1588c/) を参考に、プラグインを導入してください。

プラグインを入れたら、`05/style.scss` にコメントでSassの書き方や便利な機能を解説しているので、それに沿って記述していってください。
