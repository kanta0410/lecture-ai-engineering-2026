# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：未実施（trace 未採取）
- STEP 3 の [tool call]：未実施（trace 未採取）
- STEP 4 の [tool call]：未実施（trace 未採取）
- 気づき・疑問：MCP サーバーに登録したツールをクライアントが取得し、モデルが選んだツール呼び出しをサーバーに送り、結果をモデルに戻す。ツールの説明文と引数もモデルに渡る。システムプロンプトは、どの質問でどのツールを使うかを指示するのに役立つが、ツールを公開するために必須ではない。

## 宿題

- 取り組んだレベル：基礎・実装・発展
- やったこと：
  - **基礎**：`app/mcp_server.py` で `tools.get_lecture_summary` を MCP ツールとして登録した。
  - **実装**：既存の `tools.make_quiz` を MCP ツールとして登録した。エージェントの指示に、確認問題を求められたら `make_quiz` を使うことを追加した。
  - **発展**：2026年11月29日に[Claude Code の公式 MCP ドキュメント](https://code.claude.com/docs/en/mcp)を確認し、この演習の `app/mcp_servers.json` と比較した。
- 結果：
  - `uv run python -m app.mcp_agent --list-tools` で、`glossary_search_glossary`、`glossary_get_lecture_summary`、`glossary_make_quiz` の3つが表示された。
  - 「第2回では何を学びますか？」に対して `glossary_get_lecture_summary` が呼び出され、講義要約が MCP 経由で返ることをテストした。
  - 第99回のクイズでは、`glossary_make_quiz` が `第99回の用語が用語集にありません。` を通常のツール結果として返すことをテストした。
  - `uv run pytest -q tests/test_mcp_server.py`：9 passed。
  - STEP 2〜4 は trace を採取していないため、実際の `[tool call]` は記載していない。
- 発展の比較：
  - **設定を書く場所**：Claude Code はプロジェクトルートの `.mcp.json` に `mcpServers` を書ける。CLI の `claude mcp add` でも登録できる。
  - **コマンドで起動**：`command` と `args` を指定する。たとえば `{"command":"uv","args":["run","python","-m","app.mcp_server"]}`。CLI では `claude mcp add --transport stdio glossary -- uv run python -m app.mcp_server` と登録できる。
  - **URL で接続**：HTTP サーバーは `{"type":"http","url":"https://..."}` とする。CLI では `claude mcp add --transport http <名前> <URL>`。Claude Code の JSON 設定では URL に `type: "http"` が必要。
  - **有効になる範囲**：`local`、`project`、`user` のスコープがある。`.mcp.json` はプロジェクト用でチームと共有でき、`user` は自分の複数プロジェクトで使う設定。CLI の登録時にスコープを指定できる。
  - **この演習との違い**：`app/mcp_servers.json` は `app.mcp_agent` 専用で、リポジトリ内の `app/` に置かれている。コマンド起動の `command`・`args` は似ているが、Claude Code はプロジェクトルートの `.mcp.json` などを使う。また、この演習のクライアントは `url` があれば HTTP と判定する一方、Claude Code の URL 設定には `type` が必要。
- 気づき・疑問：MCP サーバーとエージェントを分離すると、同じサーバーのツールを異なる MCP クライアントから利用できる。ツール名・説明・引数はモデルに渡されるので、ツールが増えるとコンテキストや選択の負担が増える可能性がある。システムプロンプトで利用条件を絞ることはできるが、ツール登録そのものとは別の役割である。
