
[VS Code で Claude Code を使用する](https://code.claude.com/docs/ja/vs-code)

[サードパーティプロバイダーを使用する](https://code.claude.com/docs/ja/vs-code#use-third-party-providers)

[設定ファイルと優先順位](https://code.claude.com/docs/ja/settings)

[Anthropic compatibility](https://docs.ollama.com/api/anthropic-compatibility)

```powershell
ollama pull gpt-oss:20b

# 作業用フォルダを作成して移動
mkdir -p $HOME\ollama-claude
cd $HOME\ollama-claude

# Modelfileを作成（コンテキスト長を32Kに固定）
@"
FROM gpt-oss:20b
PARAMETER num_ctx 24576
PARAMETER temperature 0.2
PARAMETER num_predict 1024
"@ | Out-File -FilePath Modelfile -Encoding utf8

# 専用モデルをビルド
ollama create gpt-oss-claude -f Modelfile

```

```
$env:ANTHROPIC_BASE_URL="http://localhost:11434"
$env:ANTHROPIC_API_KEY="ollama"
$env:ANTHROPIC_AUTH_TOKEN="ollama"

# モデルを指定して起動
claude --model gpt-oss-claude
```

```
function claude-local {
    param([string]$Model = "gpt-oss-claude")
    $env:ANTHROPIC_DEFAULT_HAIKU_MODEL = $Model
    $env:ANTHROPIC_DEFAULT_SONNET_MODEL = $Model
    $env:ANTHROPIC_DEFAULT_OPUS_MODEL = $Model
    $env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC = "1"
    $env:DISABLE_AUTOUPDATER = "1"
    ollama launch claude --model $Model -- --dangerously-skip-permissions
}
```

```powershell
# 作業用フォルダを作成して移動
cd $HOME\ollama-claude

@"
FROM qwen3.8:27b
PARAMETER num_ctx 16384
PARAMETER temperature 0.2
"@ | Out-File -FilePath Modelfile-qwen3.8 -Encoding utf8

# 専用モデルをビルド
ollama create qwen3.8-claude -f Modelfile-qwen3.8

```
