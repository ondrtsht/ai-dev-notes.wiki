# AI（Claude Code）参照用 Spring Framework 7.1 ドキュメント環境の構築手順

このドキュメントでは、**Spring Framework 7.1 (開発版/最新版)** の公式リファレンスをローカルに抽出し、VS Code の **Claude Code 拡張（MCP Server）** に直接参照させて開発効率を最大化するための手順を解説します。

---

## 🚀 全体フロー
1. **ドキュメントの取得 & ビルド**: Spring リポジトリから 7.1 のドキュメントを生成
2. **MCP 用の配置**: AI が読みやすいフォルダ構造に整理（オプションで Markdown 変換）
3. **Claude Code の設定**: `server-filesystem` MCP を使って VS Code と連携
4. **AI の最適化**: `CLAUDE.md` を使って 7.1 の最新仕様を AI に強制認識させる

---

## 1. Spring Framework 7.1 ドキュメントの取得とビルド

Spring 7.1 の最新ドキュメント（AsciiDoc 形式）を取得してローカルでビルドします。

```bash
# 1. リポジトリをクローン
git clone https://github.com
cd spring-framework

# 2. 7.1 の開発ブランチ（またはメインブランチ）に切り替え
git checkout main  # または git checkout 7.1.x

# 3. 公式リファレンス（HTML）をローカルでビルド
./gradlew :framework-docs:asciidoctor
```

* **生の AsciiDoc ソースの場所:** `framework-docs/modules/ROOT/pages/`
* **ビルドされた HTML の出力先:** `framework-docs/build/docs/asciidoc/`

---

## 2. AI 参照（MCP）用ディレクトリの作成

AI が探索・閲覧しやすいように、専用のドキュメント格納フォルダを作成してファイルを配置します。
※ AI（Claude）は生の AsciiDoc（`.adoc`）をそのまま理解できるため、コピーするだけでも動作します。

### アプローチA：生の AsciiDoc をそのまま配置する（最速）
```bash
mkdir -p /path/to/mcp-spring-docs
cp -r framework-docs/modules/ROOT/pages/* /path/to/mcp-spring-docs/
```

### アプローチB：Markdown (`.md`) に一括変換して配置する（トークン効率重視）
Pandoc を使用して、ディレクトリ構造を維持したまま一括変換します。
```bash
cd framework-docs/modules/ROOT/pages/

find . -name "*.adoc" | while read file; do
    out_file="/path/to/mcp-spring-docs/${file%.adoc}.md"
    mkdir -p "$(dirname "$out_file")"
    pandoc "$file" -f asciidoc -t markdown -o "$out_file"
done
```

---

## 3. VS Code Claude Code 拡張（MCP）の設定

VS Code の Claude Code 拡張に、作成したドキュメントフォルダへのアクセス権を与えます。
プロジェクトのルート、またはグローバル設定ファイルに **`claude.config.json`** を作成（追記）します。

```json
{
  "mcpServers": {
    "spring-docs-filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/mcp-spring-docs"
      ]
    }
  }
}
```
*※ `/path/to/mcp-spring-docs` は、手順2で作成した実際のローカル絶対パスに置き換えてください。*

---

## 4. Claude Code を 7.1 に最適化する（コンテキスト注入）

Claude Code が古いインターネットの知識（過去の LLM の学習データ）を優先せず、**手元の 7.1 ドキュメントを最優先で参照するよう強制**するため、プロジェクトのルート直下に **`CLAUDE.md`** を作成します。

```markdown
# Project Context

## Tech Stack
- **Java:** 25+
- **Framework:** Spring Framework 7.1 (Spring Boot 4.x 世代)
- **Data:** Jakarta EE 11 / Hibernate ORM 7.3+

## AI Knowledge Guidelines (MCP)
- Spring 7.1 の最新仕様、新機能、非推奨APIについては、接続されている MCP サーバー `spring-docs-filesystem` のドキュメントを必ず最優先で検索・参照してください。
- `RestTemplate` は非推奨化されているため、HTTP クライアントの実装には `RestClient` または `HttpInterface` を使用してください。
- 最新の HTTP QUERY メソッドのサポートや Java 25 への最適化ロジックを取り入れる際は、MCP から該当するドキュメントを探して反映させてください。
```

---

## 💡 AI への指示（プロンプト）の具体例

設定完了後、VS Code 内の Claude パネルやターミナルで以下のように指示を出すことで、ローカルの 7.1 仕様に基づいた正確な開発・リファクタリングが可能になります。

* **最新仕様への書き換え指示:**
  > 「Spring 7.1 で非推奨になった `RestTemplate` のコードを、最新の `RestClient` に書き換えたいです。`spring-docs-filesystem` にある 7.1 の Web 関連ドキュメントを読み込んで、最新のベストプラクティスに沿って今開いている `ExternalApiConnector.java` を修正して。」
* **トラブルシューティング:**
  > 「Spring 7.1 への移行時にエラーが発生しました。MCP サーバー内のドキュメントから該当するエラーや移行ガイドの記述を探し、私の `WebConfig.java` の修正案を提示してください。」
