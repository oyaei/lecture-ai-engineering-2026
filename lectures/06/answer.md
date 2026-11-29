# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング とは', 'topics': ['general']})`、`aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})`
- 気づき・疑問：mcp_servers.jsonにURLを追加するだけで、簡単に外部ツールを足せることを学んだ。glossaryとfetchはツールの呼び出しが1回だけだったのに、awsは2回呼び出されたのは何故か？

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.pyにget_lecture_summary関数を追加し、「第2回では何を学びますか？」と質問
- 結果：[tool call]に`glossary_get_lecture_summary({'lecture': 2})`と表示されていて、get_lecture_summary関数を用いて第2回の講義内容を取得していることを確認できた。
- 気づき・疑問：MCPサーバのファイルに1行追加するだけで新たな関数を認識でき、AIが適切な関数を選択するようになることがわかった。
