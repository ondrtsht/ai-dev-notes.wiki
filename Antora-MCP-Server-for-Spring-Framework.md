# 🚀 Antora MCP Server for Spring Framework

このMCP（Model Context Protocol）サーバーは、Spring FrameworkのAntora形式ドキュメント（`.adoc`）を解析し、インクルード関係を動的・再帰的に結合して一本の完全なAsciiDocとしてAIに提供するカスタムMCPサーバーです。

## ✨ 主なメリット
- **完全な文脈維持**: AIが結合済みの1本のドキュメントとして正確に仕様を理解できます。
- **ディスクのクリーン化**: 一時的な結合ファイルを生成せず、Gitリポジトリを汚しません。
- **オンデマンド（省トークン）**: AIが必要とした瞬間だけ必要なリファレンスを提供します。

---

## 🛠️ 1. サーバー環境の構築 (RHEL 9)

RHEL 9上の任意の作業ディレクトリで以下のコマンドを実行し、プロジェクトを初期化してMCP公式SDKをインストールします。

```bash
mkdir -p ~/antora-mcp-server && cd ~/antora-mcp-server
npm init -y
npm pkg set type="module"
npm install @modelcontextprotocol/sdk
```

---

## 💻 2. サーバーコードの配置 (`server.js`)

プロジェクトのルート（`~/antora-mcp-server/`）に `server.js` を作成します。コード内の `ANTORA_ROOT` 定数のパスは環境に合わせて書き換えてください。完全な実装コードは上記の参照ドキュメントまたはリポジトリ構成をご確認ください。

---

## ⚙️ 3. 各種 AI クライアントへの登録方法

### ① Cursor の場合
Cursorの設定（**Settings** > **Features** > **MCP**）から **`+ Add New MCP Server`** をクリックし、名前（`spring-antora-docs`）、タイプ（`stdio`）、コマンド（`node /root/antora-mcp-server/server.js`）を指定して保存します。

### ② Claude Desktop の場合
設定ファイル（`~/.config/Claude/claude_desktop_config.json`）の `mcpServers` に以下を追記します。

```json
{
  "mcpServers": {
    "spring-antora-docs": {
      "command": "node",
      "args": [
        "/root/antora-mcp-server/server.js"
      ]
    }
  }
}
```

---

## 💡 使用方法の例
設定完了後、AIのチャットなどでドキュメントリソースを指定して読み込ませることで、インクルードがマージされた正確な情報を基にした回答が得られます。
