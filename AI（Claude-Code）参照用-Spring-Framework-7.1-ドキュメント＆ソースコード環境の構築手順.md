# AI（Claude Code）参照用 Spring Framework 7.1 ドキュメント＆ソースコード環境の構築手順

このドキュメントでは、**Spring Framework 7.1 (開発版/最新版)** の公式リファレンスと Java ソースコード（実装ロジックや Javadoc）をローカルに抽出し、VS Code の **Claude Code 拡張（MCP Server）** に直接参照させて開発効率を最大化するための手順を解説します。


* すでに似たものがある
  * https://github.com/raifdmueller/asciidoc-mcp

---

## 📂 理想的なディレクトリ構造
AI が迷子にならず最速で必要なファイルを探索できるよう、1つの「ナレッジ専用親フォルダ」に仕様（ドキュメント）と実装（重要ソースコードのみ選別）を集約します。

```text
/path/to/my-spring-knowledge/       ⬅️ 🔴 ここを「1つのMCPサーバー」として登録
├── docs/                           
│   └── (ビルド・変換した *.md または *.adoc のドキュメント群)
└── source/                         
    ├── spring-core/                # Bean定義、IoC、AOPの核
    ├── spring-beans/               # Beanファクトリ、依存注入の実装
    ├── spring-context/             # ApplicationContext、イベント、検証
    ├── spring-web/                 # RestClient、HTTP QUERY、Web一般
    ├── spring-webmvc/              # Spring MVC (Servletベース)
    └── spring-webflux/             # WebFlux (Reactiveベース)
```

---

## 1. Spring Framework 7.1 ドキュメントとソースの取得

Spring 7.1 の最新[リポジトリ](https://github.com/spring-projects/spring-framework)を取得し、公式リファレンス（HTML）をローカルでビルドします。

```bash
# 1. リポジトリを参照するバージョンでクローン
cd && mkdir -p git && cd git
git clone -b v7.1.0-M2 --depth 1 https://github.com/spring-projects/spring-framework.git
ls ~/git/spring-framework

# 2. [gradle](https://gradle.org/releases/) のインストール
dnf -y install unzip
curl -L -O https://services.gradle.org/distributions/gradle-9.8.1-bin.zip
echo "dce76f55f8e251a3a1f130eb12mkdir /usr/local/gradle0f30b3d271de2b76c9b0729d316b5a1b6dc01f gradle-9.8.1-bin.zip" | sha256sum --check
mkdir /usr/local/gradle
unzip gradle-9.8.1-bin.zip -d /usr/local/gradle
ls /usr/local/gradle/gradle-9.8.1
export GRADLE_HOME=/usr/local/gradle/gradle-9.8.1
export PATH=$GRADLE_HOME/bin:$PATH
gradle -v
tee /etc/profile.d/gradle.sh << 'EOF'
export GRADLE_HOME=/usr/local/gradle/gradle-9.8.1
export PATH=$GRADLE_HOME/bin:$PATH
EOF
chmod +x /etc/profile.d/gradle.sh

# 3. 公式リファレンスをビルド
dnf install -y java-25-openjdk-devel unzip curl findutils # gradlew 用
cd ~/git/spring-framework
./gradlew :framework-docs:assemble
subscription-manager repos --enable codeready-builder-for-rhel-9-$(arch)-rpms
dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
dnf install -y pandoc asciidoctor 
cd ~/git/spring-framework/framework-docs/modules/ROOT/
root_dir=$(pwd) && find pages -name "*.adoc" -exec sh -c '
    # 1. ROOT/partials への絶対パスを正しく組み立てて、Antoraマクロを置換した一時ファイルを作成
    sed -E "s|include::partial\\\$web/(.+)\[|include::'"$root_dir"'/partials/web/\1\[|g; s|include::web:partial\\\$([^\]+).adoc\[|include::'"$root_dir"'/partials/web/\1.adoc\[|g" "$1" > "$1.tmp"
    
    # 2. 絶対パスで部品が解決された一時ファイルを Asciidoctor で XML（DocBook）に変換
    asciidoctor -b docbook "$1.tmp"
    
    # 3. XML が無事に生成された場合のみ、Pandoc で最高品質の Markdown に一括変換
    if [ -f "${1}.tmp.xml" ]; then
        pandoc -f docbook -t gfm "${1}.tmp.xml" -o "${1%.adoc}.md"
        rm "${1}.tmp.xml"
    fi
    
    # 4. 作業用の一時ファイルをクリーンアップ
    rm "$1.tmp"
' _ {} \;
```

---

## 2. AI 参照（MCP）用ディレクトリの作成と配置

ベースとなる親フォルダを作成し、AI の探索速度を上げるために重要なソースコードだけを選別してシンボリックリンク（またはコピー）で集約します。

```bash
# 1. ベースフォルダの作成
mkdir -p /path/to/my-spring-knowledge/docs
mkdir -p /path/to/my-spring-knowledge/source

# 2. ドキュメント（AsciiDoc）を配置
cp -r /path/to/spring-framework/framework-docs/modules/ROOT/pages/* /path/to/my-spring-knowledge/docs/

# 3. 重要なソースモジュールだけをシンボリックリンクで集約 (Linux/macOS)
cd /path/to/my-spring-knowledge/source/
ln -s /path/to/spring-framework/spring-core ./spring-core
ln -s /path/to/spring-framework/spring-beans ./spring-beans
ln -s /path/to/spring-framework/spring-context ./spring-context
ln -s /path/to/spring-framework/spring-web ./spring-web
ln -s /path/to/spring-framework/spring-webmvc ./spring-webmvc
ln -s /path/to/spring-framework/spring-webflux ./spring-webflux
```
*(※ Windows の場合は `mklink /d` コマンドを使用するか、フォルダごと通常コピーしてください)*

---

## 3. VS Code Claude Code 拡張（MCP）の設定

プロジェクトのルート、またはグローバル設定ファイルに **`claude.config.json`** を作成し、集約したナレッジベースフォルダを登録します。

```json
{
  "mcpServers": {
    "spring-knowledge-base": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/my-spring-knowledge"
      ]
    }
  }
}
```
*※ `/path/to/my-spring-knowledge` は実際のローカル絶対パスに置き換えてください。*

---

## 4. Claude Code を 7.1 に最適化する（コンテキスト注入）

Claude Code が手元の 7.1 ドキュメントとソースコードを最優先で参照するよう強制するため、プロジェクトのルート直下に **`CLAUDE.md`** を作成します。

```markdown
# Project Context

## Tech Stack
- **Java:** 25+
- **Framework:** Spring Framework 7.1 (Spring Boot 4.x 世代)
- **Data:** Jakarta EE 11 / Hibernate ORM 7.3+

## AI Knowledge Guidelines (MCP)
- Spring 7.1 の最新仕様や実装を確認する際は、MCP サーバー `spring-knowledge-base` を使用してください。
- **仕様や機能概要の確認:** `spring-knowledge-base` 内の `/docs` フォルダ配下を最優先で検索してください。
- **Javaソースコード・Javadocの確認:** `spring-knowledge-base` 内の `/source` フォルダ配下から、該当するモジュール（`spring-core` や `spring-web` など）を直接探索してください。
- `RestTemplate` は非推奨化されているため、HTTP クライアントの実装には `RestClient` または `HttpInterface` を使用してください。
- 最新の HTTP QUERY メソッドのサポートや Java 25 への最適化ロジックを取り入れる際は、MCP から該当するドキュメントやソースコードを探して反映させてください。
```

---

## 💡 AI への指示（プロンプト）の具体例

* **最新仕様への書き換えと内部ロジックの検証:**
  > 「Spring 7.1 で非推奨になった `RestTemplate` のコードを、最新の `RestClient` に書き換えたいです。`spring-knowledge-base` の `/docs` から最新のベストプラクティスを読み込み、さらに `/source/spring-web` 内の `RestClient.java` の実装（特にタイムアウトやコネクション管理周りのJavadoc）を確認した上で、今開いている `ExternalApiConnector.java` を安全にリファクタリングして。」
* **例外挙動の調査:**
  > 「`HTTP QUERY` メソッドのパースに失敗した際、Spring 7.1 は内部で具体的にどの例外クラスをスローしますか？ `spring-knowledge-base` の `/source/spring-web` モジュール内を検索して、該当するバリデーションコードの実装箇所を特定して解説してください。」
