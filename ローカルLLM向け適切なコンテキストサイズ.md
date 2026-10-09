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