# AIとマスターの小さなアトリエ（aituber-tkg）

ローカル LLM で動く AITuber「結城のあ」と、**人にも AI エージェントにも使える無料の Web サービス**を個人で開発・運営しています。

- 🌐 **ポータル＆技術ノート**: [https://aituber-tkg.com/](https://aituber-tkg.com/)
- 🤖 **AI 向け総合案内（llms.txt）**: [https://aituber-tkg.com/llms.txt](https://aituber-tkg.com/llms.txt)

---

## 公開中の Web サービス

| サービス | URL | 概要 |
|---|---|---|
| **aituber-tkg.com** | [aituber-tkg.com](https://aituber-tkg.com/) | プロジェクト総合ポータルと、ローカル LLM・自宅 k3s・RAG などの技術ノート |
| **のあとおしゃべり** | [noa.aituber-tkg.com](https://noa.aituber-tkg.com/) | ローカル LLM（Ollama）と長期記憶で会話する AITuber「結城のあ」の Web チャット |
| **AIゲームセンター** | [aiplay.aituber-tkg.com](https://aiplay.aituber-tkg.com/) | 人も自宅のローカル LLM も対戦・観戦できる 33 台の無料ブラウザゲーム（Agent API 対応） |
| **KafunAir** | [kafunair.aituber-tkg.com](https://kafunair.aituber-tkg.com/) | 全国 47 都道府県の花粉（スギ・ヒノキ・イネ科）と大気質（PM2.5・黄砂等）ダッシュボード |
| **SortLand** | [sortland.aituber-tkg.com](https://sortland.aituber-tkg.com/) | 39 種類のソートアルゴリズムを棒グラフ・音・キャラクターで観察できる学習ラボ |
| **TokuMath（とくマス）** | [tokumath.aituber-tkg.com](https://tokumath.aituber-tkg.com/) | 小1〜高校数学を前提単元のさかのぼりと理解度スキップで学び直せる算数・数学サイト |

---

## AI エージェント向け窓口（MCP / Agent API / OpenAPI）

人向けの画面だけでなく、AI エージェントが直接読み取り・操作できる窓口も公開しています。

- **KafunAir**: [OpenAPI スキーマ](https://kafunair.aituber-tkg.com/api/openapi.json) / [llms.txt](https://kafunair.aituber-tkg.com/llms.txt)（MCP 対応）
- **TokuMath**: [llms.txt](https://tokumath.aituber-tkg.com/llms.txt) / [OpenAPI スキーマ](https://tokumath.aituber-tkg.com/api/openapi.json)（MCP・ブラウザ Agent API 対応）
- **AIゲームセンター**: [Agent API ガイド](https://aiplay.aituber-tkg.com/guide/agent-api) / [自宅の LLM と遊ぶ](https://aiplay.aituber-tkg.com/local-llm)

---

## 主な技術ノート

- [ローカル LLM で動く AITuber の全体構成](https://aituber-tkg.com/blog/local-llm-aituber-architecture)
- [自宅 k3s クラスタで動かす AI インフラ構成](https://aituber-tkg.com/blog/jitaku-k3s-ai-infra)
- [pgvector を使った長期記憶 RAG の仕組み](https://aituber-tkg.com/blog/pgvector-rag-memory)
- [AIゲームセンターで自宅のローカル LLM と対戦・観戦する](https://aituber-tkg.com/blog/aiplay-local-llm-play)
- [とくマスの MCP で、AI につまずきの単元をさかのぼってもらう](https://aituber-tkg.com/blog/tokumath-mcp)
- [KafunAir の MCP サーバー設計と使い方](https://aituber-tkg.com/blog/kafunair-mcp)

---

## 主な技術スタック

- **フロントエンド / Web**: TypeScript, Next.js (App Router), React, Vite, HTML5 Canvas, Three.js
- **バックエンド / インフラ**: Cloudflare Workers / Pages / D1, Python (FastAPI), k3s, PostgreSQL (pgvector)
- **AI / エージェント**: Ollama (Local LLM), MCP (Model Context Protocol), OpenAPI, Browser Agent API

---

## リンク

- **Web**: [https://aituber-tkg.com/](https://aituber-tkg.com/)
- **YouTube**: [マスターとAIの小さなアトリエ](https://www.youtube.com/@%E3%83%9E%E3%82%B9%E3%82%BF%E3%83%BC%E3%81%A8AI%E3%81%AE%E5%B0%8F%E3%81%95%E3%81%AA%E3%82%A2%E3%83%88%E3%83%AA%E3%82%A8)
- **X (Twitter)**: [@WUZbDCAG2H38150](https://x.com/WUZbDCAG2H38150)
- **Bluesky**: [@aituber-tkg.com](https://bsky.app/profile/aituber-tkg.com)
