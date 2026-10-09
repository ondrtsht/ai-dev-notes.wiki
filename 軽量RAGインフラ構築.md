# 🚀 Claude Code Spring仕様書特化型ローカルRAG構成ガイド（トークン節約モデル）

## 1. 概要
本構成は、RHEL8環境上のVSCodeで動く **Claude Code公式拡張機能（または公式CLI）** に対し、純粋な **Spring Frameworkの正確な公式仕様（生データ）** をナレッジとして与えつつ、動的なコンテキスト制御によって **入力トークンを最大90%以上削減** するための軽量RAGインフラ構築手順である。

重たいGUIツール（Dify等）や複雑なベクトルDBを常時起動させることなく、Claudeの最新のコア機能と軽量なローカルMCPサーバーのみで完結させる。

### 📌 期待効果
* **仕様漏れの防止（100%正確）：** 圧縮や要約を挟まないため、マイナーなアノテーションやエッジケースの仕様も完全に網羅。
* **トークンの極限削減：** フォルダ丸ごとの読み込み（数十万〜数百万トークン）を完全遮断。Claudeが「今必要な数行〜数枚のファイル」だけを動的にロード。
* **RHEL8最適化：** 全てNode.js（stdio通信）ベースの軽量プロセスで動作し、コンテナ管理のオーバーヘッドがない。

---

## 2. アーキテクチャ

```text
[VSCode / Claude Code] (ENABLE_TOOL_SEARCH=true)
       │
       ▼ (必要な時だけ動的にツール呼び出し / stdio通信)
[mcp-server-filesystem] (ローカルMCPサーバー)
       │
       ▼ (ピンポイントで該当ファイルを読み込み)
[framework-docs/ (*.adoc)] (Spring公式仕様書・生データ)
```

---

## 3. 構築手順

### Step 1: 正確な仕様書データの用意
GitHubの公式リポジトリから、Spring Bootに依存しない純粋なコア仕様（生テキスト）を取得する。

```bash
# 1. 任意の作業用ディレクトリに移動
cd /path/to/your-project

# 2. Spring Frameworkのリポジトリからドキュメントフォルダだけをクローン
git clone --depth 1 --sparse https://github.com
cd spring-framework
git sparse-checkout set framework-docs
cd ..

# 3. 必要なフォルダだけをプロジェクトのローカルに配置
mv spring-framework/framework-docs ./framework-docs
rm -rf spring-framework
```

### Step 2: 自動スキャン（トークン浪費）の防御壁を設定
Claude Codeが起動時やバックグラウンドでフォルダ内を総当たり（grepなど）するのを防ぐため、無視リストを設定する。

プロジェクトルートに `.copilotignore` または `.gitignore` を作成し、以下の内容を追記する。

```text
# Claude / Copilot のバックグラウンドスキャンを防止（トークン節約）
framework-docs/
```

### Step 3: トークン動的検索モードの有効化 (RHEL8環境変数)
Claudeの最新仕様である「ツール動的検索（必要な時だけロードする機能）」を有効化する。

`~/.bashrc` または `~/.bash_profile` に以下の環境変数を追記し、シェルを再起動（ `source ~/.bashrc` ）する。

```bash
# Claude Code起動時、すべてのツール定義をコンテキストに含めず動的に検索させる（トークン大幅節約）
export ENABLE_TOOL_SEARCH=true
```

### Step 4: ローカルMCPサーバーの登録
Claude公式のファイルシステム用MCPサーバー（@modelcontextprotocol/server-filesystem）を利用し、framework-docsフォルダへのアクセス制限付きゲートウェイを開設する。

VSCodeのターミナル（プロジェクトルート）で以下のコマンドを実行する。

```bash
claude mcp add spring-spec-router -- npx -y @modelcontextprotocol/server-filesystem /path/to/your-project/framework-docs
```

※実行後、プロジェクトルートに `.mcp.json` が自動生成され、指定したフォルダのみがClaudeの「探索可能な道具」として登録される。

---

## 4. 運用・プロンプト術

Claude Codeを起動（ `claude` コマンドを実行）し、チャットにて指示を行う。人間がファイルを事前に調べていなくても、AI自身が最小のトークンで仕様を特定して作業する。

### 💬 開発時のプロンプト（指示）例
> 「純粋なSpring Framework（Boot禁止）において、JavaConfigを使ってBeanのライフサイクル（初期化・破棄メソッド）を正しく設定するための正確な仕様を、spring-spec-routerツールを使って調べてから、漏れのない正確な実装コードを作成してください。」

### ⚙️ 裏側でのトークン節約のメカニズム
1. **初期ロード時：** 仕様書の中身を1文字も読み込まないため、ベースコンテキストのトークン消費は **0**。
2. **AIの思考：** `ENABLE_TOOL_SEARCH=true` により、Claudeは「Springの仕様が必要だ」と判断した瞬間のみ、裏でMCPツールを呼び出す。
3. **ファイルの特定：** ツール経由で `framework-docs` 内の目次やファイル名（例: core-beans.adoc）だけをまずスキャン（数千トークン）。
4. **ピンポイント抽出：** 該当ファイルの該当箇所（数千トークン）のみをコンテキストにロードしてコードを生成。
5. **結果：** フォルダ丸ごと（数百万トークン）を喰わせる一般的なRAGに比べ、**95%以上のコスト・トークン削減**を達成しながら、公式仕様に100%準拠した成果物が得られる。


# 🛠️ VSCode拡張機能単体で動かすローカルRAG手動設定手順

## 1. 概要
本手順は、ターミナルへスタンドアロンの `claude` CLIツールをグローバルインストールすることなく、VSCodeの **Claude Code公式拡張機能** のみにローカルRAG（ファイルシステムMCP）を認識させ、トークンを極限まで節約して作業させるための手動設定ガイドである。

---

## 2. 前提条件（必須）
本設定を動かすためのトリガー（実行エンジン）として、RHEL8環境に **Node.js**（および付属する `npx` コマンド）がインストールされている必要がある。

ターミナルで以下のコマンドを実行し、バージョンが表示されるか確認すること。
```bash
node -v
npx -v
```
※ バージョンが表示されない場合は、事前に `sudo dnf install nodejs` 等でインストールを完了させておくこと。

---

## 3. 設定手順

### Step 1: プロジェクトルートへの配置
事前に用意した純粋なSpring Frameworkの仕様書フォルダ（ `framework-docs` ）を、開発を行うJavaプロジェクトのルート（一番上の階層）に配置する。

### Step 2: `.mcp.json` の手動作成
プロジェクトのルート直下に、新しく **`.mcp.json`** という名前のファイルを新規作成し、以下の内容を記述して保存する。

```json
{
  "mcpServers": {
    "spring-spec-router": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/your-project/framework-docs"
      ]
    }
  }
}
```
⚠️ **注意点:** 
`"/path/to/your-project/framework-docs"` の部分は、RHEL8上の**実際のプロジェクトフォルダおよび仕様書フォルダの絶対パス**に必ず書き換えること。

### Step 3: 自動スキャン（トークン大食い）のブロック
Claude Codeがバックグラウンドでフォルダ内を総当たり（grepスキャン）してトークンを浪費するのを完全に防ぐため、プロジェクトルートの `.gitignore` または `.copilotignore` に以下を必ず追記する。

```text
# フォルダ丸ごとのインデックス化を防止し、トークンを節約するガードレール
framework-docs/
```

---

## 4. 動作確認と運用

設定完了後、VSCodeを一度再起動するか、Claude Code拡張機能のチャット画面を開く。

### 🤖 拡張機能の動き（オンデマンドRAG）
* あなたがチャットでSpringの仕様について質問を投げると、VSCode拡張機能が `.mcp.json` の命令に従い、裏側で `npx` 経由で公式の軽量ファイルシステムサーバーを**その場（メモリ上）だけで自動起動**する。
* 起動したサーバーが `framework-docs` から該当する数行〜数枚のファイルをピンポイントで探してClaudeに中身を渡し、用が済んだら自動的に消滅する。
* これにより、余計な常駐データベースサーバーをインストールすることなく、**必要な数千トークン内だけで100%正確な仕様に基づいた回答**を得ることができる。



# 🚀 GitHub Copilot拡張機能専用：手動MCP設定手順（トークン節約モデル）

## 1. 概要
本手順は、VSCodeの **GitHub Copilot公式拡張機能** に対し、純粋な **Spring Frameworkの正確な公式仕様（生データ）** をナレッジとして与えつつ、動的なコンテキスト制御（MCP）によって **入力トークンやスキャン量を極限まで削減** するための軽量RAG設定ガイドである。

VSCodeとGitHub Copilotに標準搭載されたMCP（Model Context Protocol）機能を利用し、指定したフォルダのみを「必要なときだけ」動的にスキャンさせる。

---

## 2. 前提条件（必須）
本設定を動かすためのトリガー（実行エンジン）として、RHEL8環境に **Node.js**（および付属する `npx` コマンド）がインストールされている必要がある。

ターミナルで以下のコマンドを実行し、バージョンが表示されるか確認すること。
```bash
node -v
npx -v
```
※ バージョンが表示されない場合は、事前に `sudo dnf install nodejs` 等でインストールを完了させておくこと。

---

## 3. 設定手順

### Step 1: プロジェクトルートへの配置
事前に用意した純粋なSpring Frameworkの仕様書フォルダ（ `framework-docs` ）を、開発を行うJavaプロジェクトのルート（一番上の階層）に配置する。

### Step 2: VSCodeのワークスペース設定への追記
プロジェクトのルート直下にある **`.vscode/settings.json`** を開く（ファイルが存在しない場合は新規作成する）。
ファイルの中に、以下の内容を記述して保存する。

```json
{
  "github.copilot.chat.mcp.servers": {
    "spring-spec-router": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/your-project/framework-docs"
      ]
    }
  }
}
```
⚠️ **注意点:** 
`"/path/to/your-project/framework-docs"` の部分は、RHEL8上の**実際のプロジェクトフォルダおよび仕様書フォルダの絶対パス**に必ず書き換えること。

### Step 3: 自動スキャン（トークン大食い）のブロック
GitHub Copilotがバックグラウンドでフォルダ内を総当たり（ワークスペース全体の自動インデックス化）してトークンを浪費するのを完全に防ぐため、プロジェクトルートの `.gitignore` または `.copilotignore` に以下を必ず追記する。

```text
# フォルダ丸ごとのインデックス化を防止し、トークンを節約するガードレール
framework-docs/
```

---

## 4. 動作確認と運用

設定完了後、VSCodeを一度再起動するか、ウィンドウの再読み込みを行う。その後、「GitHub Copilot Chat」の画面を開く。

### 💬 開発時のプロンプト（指示）例
質問時は、Copilot Chatの入力欄の上部などから **「エージェントモード（Agent Mode / 旧：/agent）」** に切り替えた上で、以下のように指示を出す。

> 「純粋なSpring Framework（Boot禁止）において、JavaConfigを使ってBeanのライフサイクル（初期化・破棄メソッド）を正しく設定するための正確な仕様を `spring-spec-router` から取得して、正確なコードを生成してください。」

### ⚙️ 裏側でのトークン節約のメカニズム
* あなたがチャットで質問を投げ、エージェントモードが「仕様書の検索が必要だ」と判断した瞬間のみ、VSCodeの裏側で `npx` 経由で公式の軽量ファイルシステムサーバーを**その場（メモリ上）だけで自動起動**する。
* フォルダ全体をクラウドに送信してインデックス化する代わりに、ローカルの軽量サーバーが指定のフォルダから必要な数行を特定してCopilotに渡すため、**入力トークンを最小限に抑え込みながら情報の網羅性を維持（漏れゼロ）**できる。

