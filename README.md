# JustQuality — Sample Code

『**Just Quality**』のサンプルコード集。

本書を読みながら手元で動かすことを想定した、章ごとのコード例・実装例・演習解答を置く公開リポジトリです。
書籍本編の原稿は別リポジトリ（private）で管理しています。

## 構成（予定）

```
JustQuality-samples/
├── ch06-terminal-echo/         # 第6章: 端末とエコー
├── ch07-screen-redraw/         # 第7章: スクリーンと差分描画
├── ch08-buffer-design/         # 第8章: テキストバッファ設計
├── ...                         # 以降、章ごとにディレクトリ
└── README.md
```

各ディレクトリは独立したモジュール（`go.mod` / `package.json` / 必要なもの）を持ち、
その章だけ clone したり、章ごとに動作確認したりできる作りを想定しています。

## 使い方

```sh
# 全章 clone
git clone https://github.com/kazu-42/JustQuality-samples.git
cd JustQuality-samples

# 特定の章のコードを動かす（例: 第6章）
cd ch06-terminal-echo
go run .
```

## エラッタ・質問

- **エラッタ（誤植・誤記の報告）**: Issue で受け付けます
- **質問・議論**: Discussions を利用してください（設定後）
- **改善提案 (PR)**: Pull Request 歓迎。[CONTRIBUTING.md](./CONTRIBUTING.md) を参照してください

## ライセンス

本リポジトリのサンプルコードは **Apache License 2.0** です。
詳細は [LICENSE](./LICENSE) と [NOTICE](./NOTICE) を参照してください。

書籍本編の原稿・図版・組版データは All Rights Reserved（非公開）で、本リポジトリには含まれません。
