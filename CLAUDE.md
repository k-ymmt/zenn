# CLAUDE.md

このファイルは、このリポジトリでClaude Code (claude.ai/code) が作業する際のガイダンスを提供します。

## リポジトリ概要

これはZennのコンテンツリポジトリで、主にSwiftとiOS開発に関する技術記事を日本語で執筆しています。Zenn CLIを使用してコンテンツを管理し、記事、書籍、技術的なスクラップを含んでいます。

## よく使用するコマンド

### Zenn CLI コマンド
```bash
# ブラウザでコンテンツをプレビュー
npx zenn preview

# 新しい記事を作成
npx zenn new:article

# 新しい書籍を作成
npx zenn new:book

# 記事一覧を表示
npx zenn list:articles

# 書籍一覧を表示
npx zenn list:books
```

### テキスト校正
```bash
# 記事に対してtextlintを実行
npx textlint articles/*.md

# 書籍の章に対してtextlintを実行
npx textlint books/*/chapters/*.md

# 特定のファイルに対してtextlintを実行
npx textlint [ファイルパス]
```

## リポジトリ構造

- **articles/**: YAMLフロントマター付きのMarkdown形式の技術記事
- **books/**: config.yamlと章ファイルを含む書籍プロジェクト
  - `bd83f216ba3167`: Swift 入門（未公開）
  - `swift-book`: 新しいSwift書籍プロジェクト（執筆中）
- **scraps/**: 短いメモや下書きを含むJSONファイル
- **planning/**: 書籍の計画ドキュメント

## 執筆ガイドライン

### 記事フォーマット
記事は以下の必須フィールドを含むYAMLフロントマターを使用します：
- `title`: 記事タイトル
- `emoji`: 代表的な絵文字
- `type`: "tech" または "idea"
- `topics`: トピックタグの配列
- `published`: 公開状態（真偽値）

### 書籍構造
書籍には以下が必要です：
- `config.yaml`: 書籍のメタデータと章の順序
- 章ファイル: config.yamlで参照されるMarkdownファイル

### 日本語文章ルール
このリポジトリは`preset-ja-technical-writing`を使用したtextlintを使用しています。主なルール：
- ":" での句読点混在を許可
- 感嘆符と疑問符を許可
- 文末での絵文字を許可
- 特定の句読点文字を設定済み

## 技術的な焦点
このリポジトリは以下を含むSwiftとiOS開発コンテンツに特化しています：
- Swift言語機能とその進化
- iOS開発プラクティス
- Xcodeデバッグとツール
- モダンなSwiftパターンとベストプラクティス