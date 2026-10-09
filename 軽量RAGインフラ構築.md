# 🚀 GitHub Copilot / Claude Code 共通：複数リファレンス対応オンデマンドRAG構成ガイド

## 1. 概要
本構成は、純粋な **Spring Framework** に加え、**WebAuthn4j** や **Servlet API** など、複数の異なる公式仕様書・生データをナレッジとしてAI（GitHub Copilot / Claude Code）に与えつつ、動的なコンテキスト制御（MCP）によって **入力トークンを極限まで削減** するための複数ディレクトリ対応版RAG設定ガイドである。

1つのMCPサーバーで複数のフォルダを管理する設定を行うことで、AIがコンテキストを混同せず、かつ無駄なスキャンによるトークン大食いを完全に防ぐ。

---

## 2. アーキテクチャ

```text
[VSCode / AIアシスタント]
       │
       ▼ (必要な時だけ動的にツール呼び出し)
[mcp-server-filesystem] (単一の軽量プロセス)
 ├── /path/to/docs/spring-framework  ──► (Spring公式仕様書)
 ├── /path/to/docs/webauthn4j        ──► (WebAuthn4jドキュメント)
 └── /path/to/docs/servlet-api       ──► (Servlet APIドキュメント)
```

---

## 3. 構築手順

### Step 1: 各種仕様書データ（生テキスト）の集約
RHEL8上の任意の共通ドキュメント配置用ディレクトリ（例: `/opt/ai-docs`）に、各テクノロジーの正確な仕様書（MarkdownやAsciidocなどの生テキスト）をそれぞれフォルダを分けて格納する。

```bash
# 1. 共通ナレッジディレクトリの作成
mkdir -p /opt/ai-docs/spring-framework
mkdir -p /opt/ai-docs/webauthn4j
mkdir -p /opt/ai-docs/servlet-api

# 2. 各リポジトリや公式サイトから仕様書（.md / .adoc等）をそれぞれのフォルダへ配置する
# （例: WebAuthn4jであれば、://github.com の /docs 内のファイル等）
```

### Step 2: 自動スキャン（トークン大食い）のブロック
AIがプロジェクト起動時に、これら大容量の仕様書フォルダをバックグラウンドで丸ごと総当たり（自動インデックス化）するのを防ぐため、開発プロジェクトルートの `.gitignore` または `.copilotignore` に以下を必ず追記する。

```text
# フォルダ丸ごとのインデックス化を防止し、トークンを節約するガードレール
#（仕様書をプロジェクトフォルダ内に内包させている場合のみ記述）
opt/ai-docs/
```

### Step 3: MCP設定への追記

アクセスを許可するディレクトリを**複数引数（配列）として追加指定**する。これにより、1つの軽量プログラムで全てのフォルダを安全かつオンデマンドに串刺し検索できるようになる。

#### 🔹 A. GitHub Copilot拡張機能で使う場合
プロジェクトルートの `.vscode/settings.json` に以下を記述する。

```json
{
  "github.copilot.chat.mcp.servers": {
    "multi-spec-router": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/opt/ai-docs/spring-framework",
        "/opt/ai-docs/webauthn4j",
        "/opt/ai-docs/servlet-api"
      ]
    }
  }
}
```

#### 🔹 B. Claude Code拡張機能で使う場合
プロジェクトルートの `.mcp.json` に以下を記述する。

```json
{
  "mcpServers": {
    "multi-spec-router": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/opt/ai-docs/spring-framework",
        "/opt/ai-docs/webauthn4j",
        "/opt/ai-docs/servlet-api"
      ]
    }
  }
}
```

---

## 4. 運用・プロンプト術

AI（Copilotのエージェントモード、またはClaude Code）を起動し、チャットにて複数の技術が絡む指示を行う。人間がそれぞれの仕様を裏で突き合わせる必要はなく、AI自身が「どのフォルダのどのファイルを見るべきか」を最小のトークンで特定して作業する。

### 💬 開発時のプロンプト（指示）例
> 「Servlet API 5.0以降の環境かつ純粋なSpring Frameworkにおいて、WebAuthn4jを組み込んでパスキー認証を処理するFilterクラスを作成したい。
> 1. `multi-spec-router` を使って、それぞれの正確な仕様書（Filterのライフサイクル、WebAuthn4jの検証クラスの使い方）を確認してください。
> 2. Spring Bootに依存しない、純粋なJavaConfigでの定義方法を含めた正確な実装コードを作成してください。」

### ⚙️ 裏側でのトークン節約のメカニズム
* 最初に数万ページの仕様書を丸ごとロードすることは一切ない（ベーストークン消費は **0**）。
* AIは「WebAuthn」「Servlet」「Filter」といったキーワードを元に、裏で自動的に `/opt/ai-docs/webauthn4j` や `/opt/ai-docs/servlet-api` の該当箇所だけを狙い撃ちでファイル閲覧（`cat`等）する。
* 複数の技術が複雑に絡み合う開発であっても、**「必要な仕様の数行」だけが合流してAIに渡る**ため、ハルシネーション（嘘）の発生率をゼロに抑えながら、トークン消費を最小限（数千トークン内）に防ぎ切ることができる。
