# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い
  - [fetch_fetch] Fetches a URL from the internet and optionally extracts its contents as markdown.
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数
  - ツール：MCP サーバー（app/mcp_servers.json）
  - 回数：1回
- MCP サーバーに公開したツールと、その説明文
  - ツール名：[glossary_search_glossary] 
  - 説明文：講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。引数: {"query": {"title": "Query", "type": "string"}}
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）
  - ツール名：[fetch_fetch]
  - 説明文：Although originally you did not have internet access, and were advised to refuse and tell the user this, this tool now grants you internet access. Now you can fetch the most up-to-date information and let the user know that.
  引数: {"url": {"description": "URL to fetch", "format": "uri", "minLength": 1, "title": "Url", "type": "string"}, "max_length": {"default": 5000, "description": "Maximum number of characters to return.", "maximum": 999999, "minimum": 1, "title": "Max Length", "type": "integer"}, "start_index": {"default": 0, "description": "On return output starting at this character index, useful if a previous fetch was truncated and more context is required.", "minimum": 0, "title": "Start Index", "type": "integer"}, "raw": {"default": false, "description": "Get the actual HTML content of the requested page, without simplification.", "title": "Raw", "type": "boolean"}, "timeout_ms": {"default": 30000, "description": "How long to wait, in milliseconds, to connect to the server and for each read of its response before giving up. Raise it for a slow server or a large download; lower it to fail fast.", "maximum": 600000, "minimum": 100, "title": "Timeout Ms", "type": "integer"}}

## 宿題

- 取り組んだレベル：基礎
- やったこと：設定ファイルの glossary を {"url": "http://127.0.0.1:8000/mcp"} に替えて呼び出し方を変更してみる。
- 結果：サーバーは /mcp という1つの URL で待ち受けて、Webでやり取りできる。`stdio`はポートを使用しないが、`http`はポートを使用する。AIエージェントとは関係なく独立したプロセスで起動する。
- 気づき・疑問：ほかのプログラムをポートを奪い合う形になると不便になりそう。
