# Search Fragments

**Cross-check answers and research all in one place.**

Ask a question or drop in a document. Search Fragments checks it against every AI and source, and tells you what’s supported, what’s worth chasing, and what can’t be found.

Is what you’re looking for findable?

This saves you opening multiple tabs and using multiple agents.

Search Fragments is the verdict engine for AI agents and the people who use them: a sourced answer, leads to follow, or not reachable. Ask a question, check a fact, describe something you half-remember, or bring a whole document. Search Fragments checks it against every AI and source and returns one verdict, so you know where you stand before you spend the effort.

When a user half-remembers something (a film, song, book, game, person, event) or asks about a paper or study, your agent checks with Search Fragments before answering. It works with your model, not instead of it: pass the model's own answer as `my_guess` (with the year and maker it believes) and the result says CONFIRMED (with a quoted source), FOUND_DIFFERENT or CANNOT_TELL, corrects wrong details with a quote, flags when the user meant another version, and returns an `answer_card`: one complete record of the answer with its DOI or registry ID and any retraction, every field sourced. For a whole document or reference list (Word, PDF or text), `scan_document` runs the verdict engine on each checkable element, one element at a time. Not for well-known facts, where normal search is faster.

**Tools, scan_document first:** `scan_document` (a whole document or reference list, one element at a time), `verify_claim`, `resolve_fragment`, `gate_probe` (check before answering, optional `my_guess`), `submit_resolution_feedback`
**Free. No signup required.**

Available in [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af9c8e708808191b8b27da399215657), [Claude](https://claude.ai/directory/search-fragments), [Gemini](https://searchfragments.com/docs#gemini), [Grok](https://searchfragments.com/docs#grok), [Le Chat](https://searchfragments.com/docs#le-chat), [Cursor](https://cursor.directory/plugins/search-fragments), [Raycast](https://www.raycast.com/raycast/model-context-protocol-registry) and [GitHub](https://github.com/mcp/com.searchfragments/search-fragments), or add the URL below to any MCP-compatible agent.

```json
{
  "mcpServers": {
    "search-fragments": {
      "url": "https://searchfragments.com/api/mcp"
    }
  }
}
```

## Why this exists

AI agents tend to become confidently wrong on fragmented queries: partial memories, indirect relationships, missing names. There's real signal in the fragment — enough for a model to recognize the pattern — but not enough to verify an answer from memory alone. The result is fluent, specific, and wrong.

Search Fragments is the verdict engine that decides, before the effort is spent, whether the search mission is viable. Every `resolve_fragment` result carries a verdict, and each verdict is a move for the agent:

- **ORIGIN_OF_TRUTH** — found, and the evidence check passed. *Agent move: answer, and cite the sources.*
- **PARTIAL_ORIGIN** — leads worth following that could not be confirmed. *Agent move: follow them or show them; do not assert any of them as the answer.*
- **NOT_REACHABLE** — Search Fragments' search reached nothing to build on. *Agent move: say it can't place it and do not fill the gap.* This is a statement about what the search reached, not a claim that the thing cannot be found.

In a test against a baseline agent on 50 hard, under-documented fragments, the baseline fabricated three specific wrong answers with no hedge — Search Fragments declined honestly on all three. Full write-up: [searchfragments.com/agent-hallucinations](https://searchfragments.com/agent-hallucinations).

More on the design philosophy: [searchfragments.com/why](https://searchfragments.com/why).

## Server details

| | |
|---|---|
| Type | Remote, streamable-http MCP server |
| Endpoint | `https://searchfragments.com/api/mcp` |
| Tools | `scan_document` (a whole document or reference list in Word, PDF or text: runs the verdict engine on each checkable element, one element at a time, and returns one verdict per element with its sources; at most 25 elements per scan, pass `offset` for the next 25), `verify_claim` (check a specific factual claim against current sources), `resolve_fragment` (a verdict on a half-remembered fragment, with evidence or leads), `gate_probe` (a few-second check before answering; with `my_guess` it confirms or questions the model's own answer), `submit_resolution_feedback` (report whether a result was right) |
| Auth | None required for basic use (free tier). OAuth 2.0 (Authorization Code + PKCE) available for authenticated use. |
| Registry | [MCP Registry](https://registry.modelcontextprotocol.io) — `com.searchfragments/search-fragments` |

See [`server.json`](./server.json) for the full MCP registry manifest.

## Links

- Website: [searchfragments.com](https://searchfragments.com)
- Privacy policy: [searchfragments.com/privacy](https://searchfragments.com/privacy)
- Terms: [searchfragments.com/terms](https://searchfragments.com/terms)
- Contact: hello@searchfragments.com

## License

MIT. See [LICENSE](./LICENSE).

## About this repository

This repository documents and points to the hosted Search Fragments MCP server. The server itself runs as a managed remote service — there's no local install; connect to the endpoint above from any MCP-compatible client.
