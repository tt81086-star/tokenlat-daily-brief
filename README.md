# TokenLat Daily Brief — a public-information Responses API recipe (v0.1.0)

Repository: `tokenlat-daily-brief`

![TokenLat Daily Brief — public-information edition](assets/hero.png)

**Public-info daily brief built on TokenLat's Responses API.** One request uses the built-in server-side `web_search` tool, then returns a short structured brief: **要闻 / 影响 / 风险 / 反方观点 / 来源 / 边界** (what happened / why it matters / risks / the other side / sources / boundary).

- **Positioning:** This is a **TokenLat Responses API standalone recipe**, not a LatCraft asset, not a LatCraft-native reproduction. It does not require or call LatCraft.
- **B-track hot-repro**: a minimal public-information reproduction inspired by `ZhuLinsen/daily_stock_analysis` (MIT; upstream commit `f697714e94d5c9715a06282d2960ef4da29dd4ae` observed 2026-12-30). **Not a port or clone**, not affiliated/endorsed; no upstream code, images, logo or data copied.
- **Not investment advice, not a trading recommendation, no brokerage/orders, no paid market feeds, no auto-trading, no scheduled/realtime/completeness promise.** Only public news returned by web_search; results may be delayed, incomplete or wrong.

## New to TokenLat? Start here

**What is TokenLat?** A cloud platform for calling AI models through one API. You sign in, create an API key (a secret string like a password for your program), and send requests to its endpoint.

**What is this repo?** A small Markdown guide + one runnable **Node.js** script. It is not an official SDK, not a LatCraft plugin/app, not a financial product, and not an official TokenLat repo.

**What you need:** Node.js 18+ (built-in `fetch`, no `npm install`); a TokenLat API key; network access. The API base is `https://apicn.tokenlat.com/v1` (override with `TOKENLAT_BASE_URL`).

**Zero to one brief — six steps:**
1. Create a TokenLat API key in the console (never commit it).
2. Install Node 18+; check `node --version`.
3. Download/clone this repo and open a terminal in the folder.
4. Set the key in that shell: `export TOKENLAT_API_KEY="sk-..."` (or `$env:TOKENLAT_API_KEY="sk-..."` in PowerShell).
5. Run the command below with your topic.
6. Read the printed brief and sources. Check `status: completed · web_search_items` and `--- sources` yourself; if the model did not search or status is incomplete, do not invent missing facts.

## Run (bring your own TokenLat key)

```bash
node daily-brief-websearch.mjs "请只基于你刚刚检索到的公开新闻，用中文写一份「AI API 与算力」公开简报：严格按标题 要闻 / 影响 / 风险 / 反方观点 / 来源 / 边界 输出；最后注明仅基于公开新闻、非投资建议。全文1000字内。" --max 3000
```

- Options: `--model <id>` (or `TOKENLAT_MODEL`), `--max <tokens>` (max_output_tokens; default 1200), `--json` raw response.
- The script env-only reads `TOKENLAT_API_KEY`; no key is stored in repo or logs.
- Search runs server-side in TokenLat **Responses API** `POST /v1/responses` with `tools:[{"type":"web_search"}]` (see TokenLat docs at https://docs.tokenlat.com/; verify the API shape against current official docs). `/v1/chat/completions` only accepts function tools, not this built-in search.

## Real observed runs (2026-12-30, this public script)

| Topic | result (our run) | evidence |
|---|---|---|
| AI API 与算力 | exit 0 · `status: completed · web_search_items: 2` · sources **7** | `evidence/ws_ai3.txt` (6,803 B) |
| 新能源汽车出海 | exit 0 · `status: completed · web_search_items: 2` · sources **7** | `evidence/ws_nev3.txt` (7,859 B) |

- `--max 1500` on these prompts returned `status: incomplete · incomplete: {"reason":"max_output_tokens"}`; **not used** as evidence. `--max 3000` gave `completed` above. The output is the model's response to real returned sources; we did not independently fact-check every cited news item.
- A separate rerun of the script got `exit 0 · completed · web_search_items: 3 · sources 11`, with all six sections and the non-investment-advice line present. It also noted the model did not obey the 1,000-character request (2,126 characters; 1,114 Chinese characters), so treat length as a soft instruction, not a guarantee.
- Model ids/routes vary by account; `--model` overrides. A 403 usually means the key/account lacks access; check the console.

## Boundaries / what this project is not

- Not a port/clone of the upstream project; no brokerage, paid feeds, orders or auto-trading; not investment/trading advice; no claim of realtime, completeness or free market data.
- Files in this repository: 7. License: code MIT © 2026 Li Sisi; docs CC BY 4.0; upstream MIT notice full text in `THIRD_PARTY_NOTICES/daily_stock_analysis.LICENSE`. Not official TokenLat/LatCraft.
- **No LatCraft asset or workflow is claimed or required.** This is a standalone TokenLat Responses API recipe; it is not a LatCraft-native reproduction.
