# Agents Documentation

## design-doc-generator

設計ドキュメント自動生成エージェント

**場所**: `.github/agents/design-doc-generator.agent.md`

### トリガーフレーズ

**日本語**
- 設計ドキュメントを生成して
- 設計ドキュメントを作成して
- このプロジェクトの設計書を書いて
- システム設計を文書化して

### 動作

1. 構造化インタビューで要件収集
2. 回答の検証・追加質問
3. `docs/design/{project-name}.md`にドキュメント生成

### 品質基準

[design-doc-guideline.md](.github/instructions/design-doc-guideline.md)に準拠：

- 要件は検証可能であること
- 決まっていないことはTBDと記載すること
- 非機能要件は定量的に記載すること
- APIはHTTPメソッド・パス・リクエスト・レスポンス例を含めること
- データモデルは主キー・インデックスを明示すること
- リスクには回避策を記載すること

### 使用例

```bash
> 新しいAPIの設計ドキュメントを生成して
# → エージェントがインタビューを開始
# → docs/design/api-name.md が生成される
```

### 出力セクション

- システム概要・要件定義
- アーキテクチャ・API設計
- データベース・セキュリティ設計
- パフォーマンス・運用要件
- リスク分析・実装計画

### 関連ファイル

- エージェント: `.github/agents/design-doc-generator.agent.md`
- ガイドライン: `.github/instructions/design-doc-guideline.md`
- プロンプト: `.github/prompts/design-doc-*.md`
- テンプレート: `.github/templates/design-doc-template.md`
