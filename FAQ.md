# FAQ

## Tersel は人間が書くための言語ですか？

主な対象は AI（LLM）です。人間が読めるようにはしてありますが、設計の判断は「生成するトークンが少ない」「自分で検証できる」「速い」を優先しています。

## なぜ S 式なのですか？

演算子の優先順位やインデントの間違いが起きないからです。`tersel fmt` でいつも同じ形に整えられるので、AI の出力がぶれにくくなります。

## Python と比べてトークンは本当に少ないのですか？

円周率 10,000 桁の例では、型・契約・テスト込みの Tersel（374 トークン）が、ロジックだけの Python（384 トークン）より少なくなりました。v0.7.2 の repairbench（LLM による生成と修正の往復）では、出力トークンが Claude Haiku で 29%、Claude Sonnet で 39% 減り、1 回目で正解する数も増えました。詳しくは [CHANGELOG](https://github.com/JohnnyYang7/tersel/blob/main/CHANGELOG.md) と [Document/](https://github.com/JohnnyYang7/tersel/tree/main/Document) を見てください。

## `tersel build` で「requires a C++17 compiler」と出ます

C++ コンパイラが見つかっていません。g++ か clang++ を入れるか、`TERSEL_CXX` でフルパスを指定してください（[[設定と環境変数]]）。`check` / `test` / `run` はコンパイラなしで使えます。

## Windows で SmartScreen の警告が出ます

署名のない exe なので出ます。「詳細情報」→「実行」で開けます。心配なときは `SHA256SUMS.txt` でファイルを確かめてください。

## `extern` を使ったら `run` でエラーになりました

C の関数を呼ぶモジュールは AOT 専用です。`tersel build` で実行ファイルにしてから動かしてください。

## `if` で型エラーが出ます

`if` の 2 つの分岐は同じ型が必要です。`put` や `+=` などの文は `void` を返すので、片方だけで何かするときは `(when 条件 文...)` を使います。

## 括弧が合わないと言われます

字下げが正しければ、`tersel fix <file>` で直せます（v0.8.1）。直せる場合は、エラーに `[HINT]` が出ます。

v0.7.3 から、エラーに開き括弧の行番号と先頭のトークン、閉じ忘れていそうな場所が出ます。例:

```text
unclosed '(' opened at line 4: (val b ... (probably missing ')' before line 5)
```

## 1.0 はいつですか？ 今の言語は変わりますか？

1.0 までは、マイナー版の間で言語が変わることがあります。予定は次のとおりです。

- v0.9: CSV・表の集計や数値計算向けの FFI ラッパーと、pandas との比較
- v0.10: `par_for` などの並列化、`Tensor<T>` と SIMD
- v1.0: NPU へのオフロード、バイナリ AST（`.tslb`）、仕様の凍結

## ファイルの拡張子は？

`.tsl` です。古い `.ail` と `.compact.ail` も読めます。

## ライセンスは？

[MIT License](https://github.com/JohnnyYang7/tersel/blob/main/LICENSE) です。
