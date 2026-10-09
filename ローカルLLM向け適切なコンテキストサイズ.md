## ローカルLLM向け適切なコンテキストサイズ提案（スペック：Ryzen 7 8840U / 32GB RAM）

ご提示いただいたPCのパーツ構成（AMD Ryzen 7 8840U、メモリ32GB DDR5-5600、1TB SSD）に基づく、ローカルLLM（Ollama）の適切なコンテキストサイズの提案です。

---

### 1. ハードウェアスペックの評価と制約

* **CPU**: AMD Ryzen 7 8840U (8コア / 16スレッド、Radeon グラフィックス内蔵)
* **メインメモリ (RAM)**: 32GB (DDR5-5600, 16GB × 2枚構成)
* **ストレージ**: 1TB SSD (PCIe Gen4 NVMe)

#### メモリ割り当ての考え方
* Windows 11のシステムや常駐アプリで約6〜8GB程度が消費されるため、LLMおよびコンテキスト（KVキャッシュ）には**最大20〜24GB程度**を安全に割り当てることができます。
* 統合メモリアーキテクチャのため、モデルのファイルサイズとコンテキストサイズ（KVキャッシュ）がRAMを共有します。

---

### 2. ソフトウェア開発向けおすすめモデルと推奨コンテキストサイズ

Ollamaで取得可能な、開発用途に優れたモデルと適切なコンテキストサイズの目安です。

| モデル名 (Ollamaタグ例) | パラメータサイズ | 推奨コンテキストサイズ | 開発での用途・特徴 |
| :--- | :--- | :--- | :--- |
| **Qwen 2.5-Coder** | 7B / 8B クラス | **8k 〜 16k** (最大32k) | コーディング性能・日本語能力ともに非常に高く、このスペックで最もバランスが良い。 |
| **DeepSeek-R1 (Distill版)** | 8B クラス | **8k 〜 16k** | 高い推論能力を持ち、複雑なアルゴリズム設計やバグの根本原因分析に向く。 |
| **Llama 3.1 / 3.2** | 8B クラス | **8k 〜 16k** | 汎用性が高く軽量。スクリプトの解説やドキュメント生成に最適。 |
| **Qwen 2.5-Coder** | 14B クラス | **4k 〜 8k** | より高いコード理解力を求める場合。モデルサイズが大きいため、コンテキストは控えめにするのが無難。 |

---

### 3. コンテキストサイズ設定のポイントと運用方法

#### ① デフォルト値からの拡張
Ollamaのモデルはデフォルトで `2048` (2k) トークンに制限されていることが多いです。複数ファイルのソースコードや長文のエラーログを読み込ませるには、最低でも **`8192` (8k)** 以上に拡張することをおすすめします。

#### ② Ollamaでの設定手順

* **コマンドラインで一時的に指定する場合:**
```bash
ollama run qwen2.5-coder:7b --set parameter num_ctx 8192
```

* **Modelfileで永続化する場合:**
1. 任意の場所に `Modelfile` という名前のファイルを作成し、以下を記述します。
```dockerfile
FROM qwen2.5-coder:7b
PARAMETER num_ctx 16384
```
2. モデルをビルドして実行します。
```bash
ollama create custom-coder -f ./Modelfile
ollama run custom-coder
```

#### ③ 運用上の注意点
* **7B〜8Bクラス ＋ コンテキスト8k〜16k** の組み合わせであれば、Ryzen 7 8840U環境でも快適な速度で動作します。
* これを超えてコンテキストを最大（32k以上）にしたり、32B以上の大型モデルをロードすると、メモリ不足（OOM）やスワップ発生による極端な速度低下を招くため注意してください。


## 結果メモ

### 8k

```
NAME                 ID              SIZE     PROCESSOR    CONTEXT    RUNNER      UNTIL
qwen2.5-coder:1.5b    d7372fd82851    1.4 GB    100% GPU     8192       llamacpp    4 minutes from now
qwen2.5-coder:7b    dae161e27b0e    5.1 GB    100% GPU     8192       llamacpp    4 minutes from now
qwen2.5-coder:14b    9ec8897f747e    10 GB    100% GPU     8192       llamacpp    4 minutes from now
```

#### qwen3-coder:30b

メモリ不足

```
500 Internal Server Error: llama-server reported out-of-memory during startup: ggml_vulkan: Failed to allocate pinned memory (vk::Device::allocateMemory: ErrorOutOfDeviceMemory) ggml_vulkan: Failed to allocate pinned memory (vk::Device::allocateMemory: ErrorOutOfDeviceMemory) ggml_vulkan: Failed to allocate pinned memory (vk::Device::allocateMemory: ErrorOutOfDeviceMemory) ggml_backend_buft_alloc_buffer_n_default: failed to allocate Vulkan0 buffer of size 805306368 llama_init_from_model: failed to initialize the context: failed to allocate buffer for kv cache
```

### 64k

```
NAME          ID              SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL
qwen3.5:9b    56671c2ab938    7.7 GB    100% GPU     65536      llamacpp    3 minutes from now
llama3.1:8b    46e0c10c039e    13 GB    100% GPU     65536      llamacpp    4 minutes from now
```

#### deepseek-r1:14b 

メモリ不足

```
500 Internal Server Error: llama-server reported out-of-memory during startup: ggml_backend_buft_alloc_buffer_n_default: failed to allocate Vulkan0 buffer of size 1073741824 llama_init_from_model: failed to initialize the context: failed to allocate buffer for kv cache
```

### 256k

```
NAME          ID              SIZE     PROCESSOR         CONTEXT    RUNNER      UNTIL
qwen3.5:9b    56671c2ab938    15 GB    9%/91% CPU/GPU    262144     llamacpp    4 minutes from now
```
## メモ

### qwen3.5:9b

思考が長い、Ollama のチャットでは経過が表示される。

### llama3.1:8b

応答早い



## 🔍 構造把握・バグ特定フェーズにおけるローカルモデル比較マップ

プロジェクト全体の俯瞰、アーキテクチャの設計レビュー、および長大な文脈からのバグ特定（根本原因分析）を行うための、メモリ32GB環境向け選定ガイドです。

ローカル環境では**「文脈（コンテキスト）を長く読み込ませるほど、メインメモリ（RAM）を激しく消費する」**という物理的制約があります。そのため、カタログ上の最大値ではなく、メモリ32GB環境で安全・安定して動かせる**「推奨設定値（安全実効コンテキスト長）」**を記載しています。

| モデル名 | 推奨設定値<br>(32GB環境の安全窓) | カタログ上の<br>最大コンテキスト | 特徴・選ぶべき理由 | メモリ32GB環境での動作感 |
| :--- | :--- | :--- | :--- | :--- |
| **Qwen 3.5 (9B)** | **`64,000` 〜 `128,000`** | 262K ~ 1M+ | **圧倒的な長文読み込み量。** 複数ファイルやフレームワークのソース、大量のログを一発で流し込んで「地図」を作らせるなら現状これ一択。 | 🚀 **爆速・非常に快適**<br>（メモリに余裕があるため、長文でも安定動作） |
| **DeepSeek-R1-Distill-Qwen-14B** | **`32,000` 〜 `64,000`** | 128K | **思考（Reasoning）特化型。** `<think>`タグ内部で自問自答し、複雑に入り組んだロジックの矛盾や、再現の難しい難解なバグの根本原因を人間並みに推理する。 | 🐢 **普通（思考時間はかかる）**<br>（14Bは本体が重いため文脈は絞る。回答前に数十秒の思考あり） |
| **Llama-3.1-8B-Instruct** | **`64,000` 〜 `128,000`** | 128K | **情報の見落としリスクが最小。** Metaの徹底した調整により、128Kの限界までコードを詰め込んでも、特定の関数や依存関係をロストしない驚異的な検索精度を誇る。 | ⚡ **爆速・超快適**<br>（サクサク動き、リソースをほとんど消費しない） |
| **Mistral-Large (24B量子化版)** | **`32,000` 〜 `64,000`** | 128K | **高度なシステム設計・言語化。** 複雑なエンタープライズ系アーキテクチャの解説や、多言語が混在する大規模システムのドキュメント解釈能力が高い。 | 🛠️ **やや重量級**<br>（4bit量子化で約15GB消費するため、コンテキストは控えめを推奨） |

### 🎯 クイック選定フロー

1. **プロジェクト全体のファイル数が多く、文脈が10万文字を超える場合**
   👉 `Qwen 3.5 (9B)` で広大なコンテキスト窓を活かして全体像を捉える。
2. **コードの量は128K以内に収まるが、なぜバグが出るのか原因が全く分からない場合**
   👉 `DeepSeek-R1-Distill-Qwen-14B` にエラーログとコードを渡し、じっくり推理させる。
3. **128Kギリギリまでファイルを詰め込み、一字一句見落とさずに依存関係を解析させたい場合**
   👉 信頼性の高い `Llama-3.1-8B-Instruct` を使用する。

---

### ⚠️ 設定時の注意点（メモリ不足・フリーズ対策）

お使いの開発支援ツール（Aider、Cline、あるいはVS Code拡張など）でコンテキスト長（トークン数）を指定する際は、表の「推奨設定値」を参考に上限を絞ってください。

限界までコンテキストを広げすぎると、文脈保持用メモリ（KVキャッシュ）が数十GB単位で膨れ上がり、**OSごとPCがフリーズするか、ツールが強制終了（OOMエラー）する原因**になります。まずは `64,000` 程度からスタートし、タスクの規模やメモリの空き状況に応じて調整してください。
