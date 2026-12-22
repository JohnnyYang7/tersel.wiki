# Tersel Wiki

**Tersel** は、AI エージェント（LLM）がコードを書き、自分で検証し、速く動かすことを前提に作った、静的型付きのプログラミング言語です。名前は *Terse*（簡潔）+ *Expression Language* から来ています（初期の試作名は AILang）。

- **トークンが少ない**: 1 トークンで済む正準語彙（`i64` `vec` `at` `put` `fmt` `+=` など）とフラットな `do` / `var` ブロック
- **自分で検証できる**: 厳格な静的型、エフェクト宣言（`!(io)` `!(mut)` `!(fs)` `!(ffi)`）、`pre` / `post` 契約、モジュールに埋め込む `(test ...)`
- **速い**: リークゼロ（`leaked=0`）の決定論的参照カウント VM と、手書き C++ 並みの C++17 AOT コンパイル（`tersel build`）

現在の版は **v0.8.2（Pre-release）** です。1.0 までは、マイナー版の間で言語が変わることがあります。

## ページ一覧

| ページ | 内容 |
| :--- | :--- |
| [[インストール]] | ビルド済みバイナリの入手、ソースからのビルド、C++ コンパイラが要る場面 |
| [[使い方]] | 最初のプログラム、`check` / `test` / `run` / `fmt` / `build` / `fix` / `patch` の使い分け |
| [[言語の基本]] | 構文・型・エフェクト・契約・テストを短くまとめたもの |
| [[設定と環境変数]] | `TERSEL_CXX`、`AILANG_MEM_STATS`、`--link` / `-l` / `-L` |
| [[リリース手順]] | 版を上げてタグを push するまでの手順（開発者向け） |
| [[FAQ]] | よくある質問とつまずきやすい点 |

## 正式な資料（リポジトリ内）

Wiki は入門用のまとめです。正確な仕様はリポジトリの文書を見てください。

- 言語仕様: [SPEC.md](https://github.com/JohnnyYang7/tersel/blob/main/SPEC.md)（[日本語](https://github.com/JohnnyYang7/tersel/blob/main/Document/jp/SPEC_jp.md)）
- 変更履歴: [CHANGELOG.md](https://github.com/JohnnyYang7/tersel/blob/main/CHANGELOG.md)（[日本語](https://github.com/JohnnyYang7/tersel/blob/main/Document/jp/CHANGELOG_jp.md)）
- 開発ルール: [AGENTS.md](https://github.com/JohnnyYang7/tersel/blob/main/AGENTS.md)（[日本語](https://github.com/JohnnyYang7/tersel/blob/main/Document/jp/AGENTS_JP.md)）
- 設計資料・比較実験: [Document/](https://github.com/JohnnyYang7/tersel/tree/main/Document)
