# コントリビューション

本リポジトリへの貢献を歓迎します。Issue・Pull Request どちらも受け付けています。

## 貢献の種類

- **エラッタ報告**: 書籍本編またはサンプルコードの誤りを Issue で報告
- **サンプルコード改善**: より明確・簡潔・Just なコードへの書き換え
- **新しい演習解答**: 章末の演習問題に対する別解の提案
- **環境差分対応**: 特定の OS・バージョンで動かなかった問題の修正

## Pull Request のルール

### DCO サインオフ

本リポジトリは **Developer Certificate of Origin (DCO)** を採用しています。
Pull Request のすべてのコミットに `Signed-off-by` 行が必要です。

```sh
git commit -s -m "あなたのコミットメッセージ"
```

これは以下に同意したことを意味します:

> I certify that the contribution was created in whole or in part by me
> and I have the right to submit it under the Apache License 2.0.

DCO 全文: <https://developercertificate.org/>

### ライセンス

本リポジトリは Apache License 2.0 です。Pull Request は同ライセンスで受理されます。
著作権は貢献者本人に残ります（CLA は採用していません）。

### コードスタイル

- 言語ごとの標準フォーマッタ（`gofmt`、`prettier`、etc.）に従う
- 章の番号・命名規則は既存ディレクトリに合わせる
- コメントは必要最低限（`Just Quality` 精神）

## Issue のテンプレート（目安）

### エラッタ報告

- **該当箇所**: 第 N 章 N.N 節、またはファイルパス
- **現在の内容**:
- **提案する修正**:
- **根拠**:

### バグ報告

- **OS / 言語 / バージョン**:
- **再現手順**:
- **期待される挙動**:
- **実際の挙動**:

## 書籍本編の改訂依頼

書籍本編（原稿）は別リポジトリ（非公開）で管理されています。
本編の改訂（誤字脱字・論理誤り等）は、本リポジトリの Issue から受け付けます。
著者が判断のうえ、本編に反映・公開時に謝辞します。

## 質問

実装の質問・ディスカッションは Discussions をご利用ください（設定後）。
コードを動かす上で詰まった場合の Issue も歓迎します。
