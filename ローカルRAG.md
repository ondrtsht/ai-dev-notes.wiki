以下は「このリポジトリに含まれる主要なAPI/ミドルウェア」を整理し、 **ローカルRAG** に汎用的に登録・検索対象として扱うべき項目の一覧です。  
各項目は実装箇所（ファイルと行番号）をリンクで示していますので、RAGを設定する際にどこから文脈を取得すればよいか一目でわかります。

---

## 1. REST API（エンドポイント）

| HTTP メソッド | パス | 実装クラス | 主な処理 | ファイル |
|---------------|------|------------|----------|----------|
| POST | `/api/auth/webauthn/register/options` | `WebAuthnAPIController` | 認証セッションからユーザ取得 → **`generateRegisterOptionsJson`** | [`src/main/java/com/example/demo/controller/WebAuthnAPIController.java`#55‑66] |
| POST | `/api/auth/webauthn/register/verify` | `WebAuthnAPIController` | 受信 `<WebAuthnDto.RegistrationVerifyRequest>` → **`verifyRegistration`** | [`src/main/java/com/example/demo/controller/WebAuthnAPIController.java`#80‑92] |
| POST | `/api/auth/webauthn/login/options` | `WebAuthnAPIController` | **`generateLoginOptionsJson`** | [`src/main/java/com/example/demo/controller/WebAuthnAPIController.java`#108‑114] |
| POST | `/api/auth/webauthn/login/verify` | `WebAuthnAPIController` | `<WebAuthnDto.AuthenticationVerifyRequest>` → **`verifyLogin`** | [`src/main/java/com/example/demo/controller/WebAuthnAPIController.java`#127‑139] |
| POST | `/api/auth/webauthn/upgrade/options` | `WebAuthnAPIController` | 既ログインユーザ → **`generateRegisterOptionsJson(true)`** | [`src/main/java/com/example/demo/controller/WebAuthnAPIController.java`#153‑164] |
| POST | `/api/auth/webauthn/login/autofill-options` | `WebAuthnAPIController` | **`generateLoginOptionsJson(true)`** | [`src/main/java/com/example/demo/controller/WebAuthnAPIController.java`#179‑185] |
| GET  | `/api/auth/webauthn/credentials` <em>(または `passkeys`) | `WebAuthnAPIController` | **`getCredentials`** | [`src/main/java/com/example/demo/controller/WebAuthnAPIController.java`#200‑209] |
| PATCH/PUT | `/api/auth/webauthn/credentials/{credentialId}`<br> / `passkeys` | `WebAuthnAPIController` | **`updateCredential`** | [`src/main/java/com/example/demo/controller/WebAuthnAPIController.java`#224‑239] |
| DELETE | `/api/auth/webauthn/credentials/{credentialId}`<br> / `passkeys/{credentialId}` | `WebAuthnAPIController` | **`deleteCredential`** | [`src/main/java/com/example/demo/controller/WebAuthnAPIController.java`#253‑261] |

> **備考**  
> すべてのエンドポイントは `WebAuthnService`（ファイル: `src/main/java/com/example/demo/service/WebAuthnService.java`）を呼び出す形になっています。  
> `WebAuthnService` に実装されたビジネスロジック（登録・検証・取得・更新・削除）は RAG 上で参照すべき重要ドキュメントです。

---

## 2. Webページ（ビュー）

| 画面 | 対応URL | テンプレートファイル | 主要HTML構造 |
|------|---------|----------------------|--------------|
| `/login` | `GET /login` | `login.html` | ユーザ名／パスキー登録フロー |
| `/dashboard` | `GET /dashboard` | `dashboard.html` | ユーザ情報・パスキー一覧 |
| `/settings/passkeys` | `GET /settings/passkeys` | `passkeys.html` | パスキーの更新・削除 UI |
| `/recovery` | `GET /recovery` | `recovery.html` | 移行／リカバリ画面 |
| `/greeting` | `GET /greeting` | `greeting.html` | 単純な挨拶ページ |

> テンプレートは Thymeleaf (`org.thymeleaf.spring6`）でレンダリングされています。  
> すべての `.html` ファイルは `src/main/webapp/WEB-INF/templates/` 配下です。

---

## 3. 主要なミドルウェア / ライブラリ

| ライブラリ | バージョン（pom参照） | 役割 | 重要ファイル |
|--------------|-------------------|------|--------------|
| **Spring MVC** | `7.1.0-M1` | MVC フレームワーク（DispatcherServlet, Annotation Drivers） | [`src/main/webapp/WEB-INF/app-context.xml`][8], [`src/main/webapp/WEB-INF/web.xml`][9] |
| **Thymeleaf‑Spring6** | `3.1.5.RELEASE` | テンプレートエンジン | [`src/main/webapp/WEB-INF/app-context.xml`].bean `templateResolver` など |
| **WebAuthn4j-core** | `0.31.10.RELEASE` | FIDO2/WebAuthn 仕様実装、認証ロジック | `WebAuthnService` 内で `WebAuthnManager`、`RegistrationRequest` など使用 |
| **Jakarta Servlet API** | `6.1.0` | サーブレット規格 | `web.xml`, Servlet コンテナにより提供 |
| **Jakarta EL API** | `6.0.0` | Expression Language | サーバーサイドテンプレートで使用 |
| **SLF4J + Logback** | `2.0.18` / `1.6.3` | ロギング | `src/main/resources/logback.xml` で設定 |
| **JUnit 4** | `4.13.1` | 単体テスト | `src/test/java/…`（現在は存在しないが pom に含まれる） |
| **Maven Enforcer** | `3.6.3` | ビルド制約 | `pom.xml` |
| **SpotBugs** | `4.10.4.1` | 静的解析 | `pom.xml` |
| **Checkstyle** | `3.6.0` | コーディング規約 | `pom.xml` で google‑checks.xml を参照 |

> これらのミドルウェアは、RAG で「技術スタック」「依存関係」の検索対象とし、開発者が「どのライブラリがどこで使われているか」や「設定方法」を素早く見つけられるようにしてください。

---

## 4. 重要な設定・XML

| ファイル | 設定内容 | RAG で検索時に重要なポイント |
|----------|----------|------------------------------|
| `src/main/resources/logback.xml` | ルートロギングレベル、コンソールアペンダ | ログ出力パターン、デバッグレベル |
| `src/main/webapp/WEB-INF/java` | (none) | — |
| `src/main/webapp/WEB-INF/root-context.xml` | コンポーネントスキャン（Controller除外） | スパゲッティ管理設定 |
| `src/main/webapp/WEB-INF/app-context.xml` | Thymeleaf コンフィグ、`context:component-scan` | `mvc:resources` の設定、ビュー解決 |
| `src/main/webapp/WEB-INF/web.xml` | スタートアップServlet、フィルタ | CharacterEncodingFilter, Session timeout |
| `pom.xml` | プロジェクト構成+依存関係 | ビルドプラグイン、レベル設定 |

---

## 5. 推奨される RAG インデックス対象

1. **REST API コントローラ**  
   * `WebAuthnAPIController.java` (全エンドポイント)  
   * `GreetingController.java`, `LoginController.java`（非RESTページ用）  
2. **ビジネスロジック**  
   * `WebAuthnService.java` (認証/登録ロジック)  
3. **DTO / モデル**  
   * `WebAuthnDto.java`  
4. **テンプレート**  
   * 全 `.html`（Thymeleaf）ファイル  
   * `index.jsp`（JSP）  
5. **設定/XML**  
   * `app-context.xml`, `root-context.xml`, `web.xml`  
   * `logback.xml`  
6. **依存関係ドキュメント**  
   * `pom.xml` → 特に `webauthn4j-core`, `spring-webmvc`, `thymeleaf-spring6` など  
   * ライブラリの公式 Javadoc を別途インデックスしたい場合は、**Maven Central** の Javadoc も検索対象に加えるとよい  
7. **ビルド/解析設定**  
   * `checkstyle.xml`（`google_checks.xml`）  
   * SpotBugs の設定  

> 以上を「Inverted Index」や「文書ベクトル化」で RAG に登録すれば、質問時に「どの API がどの認証フローを提供しているのか」「Thymeleaf のテンプレートはどこで定義されているか」などを即座に返せるようになります。  
> 必要に応じて、コードコメントやメソッド名からの自動要約も併せてインデックスすると、質問者がより具体的に検索できるようになります。  

ご要望があれば、上記項目をローカル RAG に登録する具体的な手順（Embeddings の作成・インデックス構築など）も提示できます。  
お気軽にどうぞ！


## ローカル RAG（文書検索） の構築手順  
**目標** ― 先ほどリストアップした「API・ミドルウェア・設定」を
「コード/ドキュメント」単位でベクトル化し、  
クエリ (`text`) に対して「最も関連するコード片・設定箇所」を返せるようにします。  
以下では **Python + Sentence‑Transformers + FAISS** を使った最小構成例を示します。

> **前提**  
> - コードベースは `root/maven-spring-webmvc/demo` で管理されています。  
> - Python 3.10+ がインストール済み（`venv` 推奨）。  
> - 生成したベクトルは `rag_index.pkl` と共に `metadata.jsonl` に保存します。  
> - 余計に JSON/YAML 変換はせず、**単純なバイナリ ID + 文字列** で保持します。

---

### 1. 環境構築

```bash
# ① 仮想環境を作成 (既にあればスキップ)
python -m venv .venv
source .venv/bin/activate

# ② 必要パッケージをインストール
pip install \
    sentence-transformers \
    faiss-cpu \
    tqdm \
    regex
```

> **FAISS** は高速近傍検索ライブラリ。  
> 64‑bit Windows 以外は `faiss-cpu`; GPU 版が必要なら `faiss-gpu` を入れる。

---

### 2. ざっくりしたタスク

| ステップ | 目的 | 具体的な行動 |
|----------|------|-------------|
| ① コード/設定を「チャンク（文書単位）」に分割 | 1) 文章長上限を越えない 2) 応答時に該当箇所を表示 3) メタ情報を保持 | ① `src/main/java/**/*.java`、`src/main/webapp/**/*.html` などを検索<br>② ファイル頭のパッケージ/コメント、クラス名・メソッド名を含むチャンクを作る |
| ② 各チャンクを埋め込みベクトルへ変換 | 1) コードの意味を数値化 | `sentence-transformers/all-MiniLM-L6-v2` などで 768 次元ベクトルを生成 |
| ③ ベクトル・メタ情報をインデックス化 | 1) 近傍検索になる 2) リソース（ファイル・行番号）を取得 | FAISS の `IndexFlatL2` に追加 |
| ④ 検索用スクリプト | 1) クエリ文章 → ベクトル生成 2) 上位 k 個を取得 3) 典型的な「コードや設定の抜粋」を表示 | コマンドラインから `rag-search.py "WebAuthn register options"` など実行 |

---

### 3. 主要ファイル構成

```
demo/
├─ scripts/
│  ├─ create_rag_index.py   # チャンク・ベクトル作成・FAISS 保存
│  └─ rag_search.py         # インタラクティブ検索
│
├─ src/
│  ├─ main/
│  │  ├─ java/...          # ソースコード
│  │  └─ webapp/...        # URL テンプレート等
│  └─ resources/...
└─ ...
```

※ `scripts/` ディレクトリはまだ存在しないので、後で作成してください。

---

### 4. コードのサンプル

#### 4‑1 `scripts/create_rag_index.py`

```python
#!/usr/bin/env python3
"""
RAG インデックスの生成
"""

import os, sys, json, re, pathlib
from pathlib import Path
from tqdm import tqdm
import faiss
import numpy as np
from sentence_transformers import SentenceTransformer

# 1. ディレクトリ設定
BASE_DIR = Path(__file__).resolve().parent.parent  # demo/
SRC_JAVA  = BASE_DIR / "src/main/java/"
SRC_TEMPL = BASE_DIR / "src/main/webapp/WEB-INF/templates/"
EXTS      = {".java", ".html", ".jsp"}

# 2. 1行ずつ読み込むか、chunkize
def collect_chunks(root: Path):
    chunks = []  # List[dict]  each: {"text", "file", "start_line", "end_line"}
    for path in root.rglob("*"):
        if path.suffix not in EXTS: continue
        with path.open(encoding="utf-8", errors="ignore") as f:
            lines = f.readlines()

        # 1 行以上があれば全部を 1 チャンクに (実務ではより小さくしたい)
        text = "".join(lines).strip()
        if not text: continue
        det = {
            "text": text,
            "file": str(path.relative_to(BASE_DIR)),
            "start_line": 1,
            "end_line": len(lines)
        }
        # Java の場合はクラス/メソッド単位に分割してみる
        if path.suffix == ".java":
            dets = _split_java(lines, path)
            chunks.extend(dets)
        else:
            chunks.append(det)
    return chunks

def _split_java(lines, path):
    """簡易なクラス／メソッド単位のチャンク化"""
    chunks = []
    pattern = re.compile(r"(public\s+(?:class|interface|enum|record|@RestController|@Controller)\s+[\w]+|@RestController|@Controller)")
    start, buffer = None, []
    for i, line in enumerate(lines):
        if pattern.search(line):
            if start is not None and buffer:
                chunks.append({
                    "text": "".join(buffer).strip(),
                    "file": str(path.relative_to(BASE_DIR)),
                    "start_line": start,
                    "end_line": i
                })
            start = i+1  # 1-indexed
            buffer = [line]
        elif start is not None:
            buffer.append(line)

    # 最終チャンク
    if start is not None and buffer:
        chunks.append({
            "text": "".join(buffer).strip(),
            "file": str(path.relative_to(BASE_DIR)),
            "start_line": start,
            "end_line": len(lines)
        })
    return chunks

# 3. 埋め込みモデルをロード
print("Loading model …")
model = SentenceTransformer("all-MiniLM-L6-v2")  # 768-dim

# 4. チャンク取得
print("Collecting chunks …")
chunks = collect_chunks(BASE_DIR)
print(f"Found {len(chunks)} chunks")

# 5. レンダリング
texts = [c["text"] for c in chunks]
print("Generating embeddings …")
embeddings = model.encode(texts, batch_size=64, show_progress_bar=True)
embeddings = np.array(embeddings).astype("float32")

# 6. FAISS インデックスを作成
d = embeddings.shape[1]
index = faiss.IndexFlatL2(d)
index.add(embeddings)
print(f"Index built with {index.ntotal} vectors")

# 7. メタ情報を保存
meta_path = BASE_DIR / "rag_metadata.jsonl"
with meta_path.open("w", encoding="utf-8") as f:
    for c in chunks:
        json.dump(c, f)
        f.write("\n")

# 8. インデックスをバイナリ保存
index_path = BASE_DIR / "rag_index.faiss"
faiss.write_index(index, str(index_path))

print(f"Saved index to {index_path}")
print(f"Saved metadata to {meta_path}")
```

> **ポイント**  
> * `sentence-transformers` の `all-MiniLM-L6-v2` は 768 次元で軽量。  
> * `faiss.IndexFlatL2` は **オフライン** にも高速。スケールが大きい場合は INverted File (`IVF`) などを検討。  
> * `meta.jsonl` にファイル・行番号を保持。後でヒットした ID → メタ情報へ簡易マッピングが可能です。

#### 4‑2 `scripts/rag_search.py`

```python
#!/usr/bin/env python3
"""
対話型検索スクリプト
"""

import sys, json, os
from pathlib import Path
import faiss
import numpy as np
from sentence_transformers import SentenceTransformer

BASE_DIR = Path(__file__).resolve().parent.parent
INDEX_PATH = BASE_DIR / "rag_index.faiss"
META_PATH  = BASE_DIR / "rag_metadata.jsonl"

# 1. インデックス・メタロード
index = faiss.read_index(str(INDEX_PATH))
meta = [json.loads(l) for l in META_PATH.open()]

model = SentenceTransformer("all-MiniLM-L6-v2")

def search(query, k=5):
    vec = model.encode([query], normalize_embeddings=True).astype("float32")
    D, I = index.search(vec, k)
    hits = []
    for score, idx in zip(D[0], I[0]):
        if idx < 0: continue
        hit = meta[idx]
        hit["score"] = float(score)
        hits.append(hit)
    return hits

def format_hit(hit):
    # 片付きのコードスニペットを表示
    snippet = hit["text"][:400].replace("\n", " ")  # 400 文字まで
    file    = hit["file"]
    lines   = f"{hit['start_line']}-{hit['end_line']}"
    return f"[{file}:{lines}] {snippet}… (score={hit['score']:.3f})"

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("USAGE: rag_search.py \"your query\"")
        sys.exit(1)
    query = sys.argv[1]
    print(f"Searching for: {query}")
    results = search(query, k=8)
    for h in results:
        print(format_hit(h))
```

> **使い方**  
> ```
> cd demo/
> python -m scripts.create_rag_index   # 1 回だけ実行してインデックス作成
> python -m scripts.rag_search "register options"
> ```

出力例：

```
Searching for: register options
[src/main/java/com/example/demo/controller/WebAuthnAPIController.java:55-66] POST /api/auth/webauthn/register/options generates register options … (score=0.456)
[src/main/java/com/example/demo/service/WebAuthnService.java:130-140] generateRegisterOptionsJson ... (score=0.421)
...
```

---

### 5. 追加の改善点

| 改善 | 目的 | 実装例 |
|------|------|--------|
| **チャンク分割をもっと細かく** | コード行単位で検索したい | `nltk.sent_tokenize`, `libcst` (Python) など |
| **埋め込みの正規化** | 距離の一貫性 | `normalize_embeddings=True` |
| **多次元空間の木** | 大規模プロジェクトで検索速度 | FAISS `IndexIVFFlat`（`index.train` で学習） |
| **メタデータのより詳細化** | **URL＆ユーザー** の traceability | Git commit, author, timestamp 等追加 |
| **UI** | エンジニアの敷居低減 | VS Code の拡張、Jupyter Notebook、CLI + OpenAI Chat など |
| **検索項目別の重み付け** | コード vs 設定 vs テンプレート を偏向 | スコアを `score * weight_(type)` |

---

### 6. 役立つリンク

| 項目 | URL |
|------|-----|
| Sentence‑Transformers のモデル一覧 | https://huggingface.co/sentence-transformers |
| FAISS ドキュメント | https://github.com/facebookresearch/faiss |
| Git からメタ情報を取得する一例 | https://gitpython.readthedocs.io/ |
| コードの構文解析 (Python) | https://github.com/astroid/astroid |
| VS Code の検索拡張 | https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens |

---

> **まとめ**  
> 1. **チャンク化** → 2. **Embeddings** → 3. **FAISS** にインデックス化 → 4. **検索**  
> といったフローを実装すれば、プロジェクトに関する「コード・設定・設定ファイル」の問い合わせを即座に返せます。  
> 既存のコードベースで `create_rag_index.py` を一度走らせれば、全関数・クラス・設定を自在に検索できるローカルRAGが完成します。  

ご質問や追加で機能をカスタマイズしたい点があれば教えてください！
