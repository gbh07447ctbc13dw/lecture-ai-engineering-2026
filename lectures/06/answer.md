# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：MCPサーバーとか、awsとかは安心できる気がするけど、逆にそれ以外のメジャーでないURLのMCPの中身をどうやって良し悪しつけるかは難しい。それこそAIに聞けということか？

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を追加した。
- 結果：
  - git status で変更は app/mcp_server.pyと、演習の app/mcp_servers.jsonだった。
  - --list-tools の一覧に glossary_get_lecture_summary が増え、ツールは8個になった。
  - 「第2回では何を学びますか？」と質問すると、`[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の要点に沿って回答した（入力 5,942 tokens / 出力 322 tokens / モデル応答 2 回）。
  - uv run pytest -q は 21 passed だった。
- 気づき・疑問：一般的な呼び出し先を変える手順と確認の仕方は分かったと思うが、やはりメジャーでないURLのMCPの中身をどう判断するか？claudeなりのAIに確認してもらう手もあると思うが、プロンプトインジェクションの被害も怖い。READMEやコード自体にプロンプトインジェクションが仕込まれていたら、その確認も当てにならないのでは。
