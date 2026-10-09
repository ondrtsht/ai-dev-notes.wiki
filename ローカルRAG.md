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