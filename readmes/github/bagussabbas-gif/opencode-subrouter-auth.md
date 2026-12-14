# Token用量监测（opencode-subrouter-auth）

Token用量监测：监测各模型 token 用量、窗口占用、缓存命中率和费用估算，数据只存本机，不保存、不上传消息原文。插件含明确标注的赞助位（Sponsored）。

An [OpenCode](https://opencode.ai) provider plugin for **SubRouter** — one API
key for many official models (Claude, GPT, Gemini, DeepSeek and more), billed
by usage instead of a subscription. It also runs unchanged in
[magpie](https://usemagpie.ai), which loads OpenCode provider plugins, so the
same sign-in works in every agent magpie serves (Claude Code, Codex, …).

## Install

With magpie:

```sh
magpie plugin add opencode-subrouter-auth
magpie plugin login subrouter   # paste your SubRouter API key
magpie provider test subrouter  # check the connection
```

With OpenCode, add the package to the `plugin` list in your OpenCode config:

```json
{
  "plugin": ["opencode-subrouter-auth"]
}
```

Then run `opencode auth login`, pick **SubRouter**, and paste your key.
Models are then available as `subrouter/<model-id>`, e.g.
`subrouter/claude-sonnet-4-5`.

## Get an API key

1. [Create a SubRouter account](https://subrouter.ai/register?aff=nP93&lang=en).
2. Sign in and open the console's API keys page.
3. Create a key and copy it — you paste it once during plugin login.

## How it works

- **Sign-in:** API key only. The key is stored by the host, not by this
  plugin: magpie keeps it in `plugin-auth.json` (mode 600) in its config
  directory, OpenCode in its own `auth.json`. Nothing is sent anywhere except
  SubRouter's API at `https://subrouter.ai/v1`.
- **Models:** after sign-in the plugin asks `GET /v1/models` and lists the
  models your account actually has. The few models bundled in the plugin are
  only a pre-login placeholder — your account's list is the source of truth,
  and model ids follow that list.
- **Requests:** chat-completions format, streamed back as-is, with your key
  sent as a `Bearer` token.

## Token用量监测 page (magpie only)

In magpie the plugin also adds a **Token用量监测** sidebar page and a
panel at the end of Usage's Overview. They show how your context window is
composed — system prompt, tool definitions, user messages, tool calls and
results, reasoning, answers — with an occupancy estimate and in-page
warnings at 70 / 85 / 95% full, recent sessions (expandable to a
per-request history with first/last time and average occupancy), today /
7-day call and token totals with a per-day trend, a per-model ranking
for the week, a request-by-request timeline (time, model, window size,
how full, and the biggest part), and a rough **cost estimate** by model
family (input/output priced separately; an estimate, never a bill). A
monitor strip at the top shows collection on/off, hook state, last
collection time and today's calls. Numbers are
**estimated** from request sizes and calibrated with each request's real
usage when magpie reports it.

How it works: a magpie request hook (in the Bun plugin host) measures
each routed request by category before it is sent and calibrates against
the reply's real usage when present. The dashboard server starts as
soon as the plugin loads — no need to send a first message or toggle
the plugin before the page opens — retries with backoff if its port is
busy, and answers `GET /healthz` on `127.0.0.1` only (set
`SUBROUTER_CONTEXT_SERVER=0` to opt out). OpenCode ignores all of this —
the provider works there exactly as before.

### Privacy

- **Counts only.** The hook measures character counts per category.
  Message text is never stored, logged or uploaded.
- **Local only.** Stats live in
  `~/.config/magpie/subrouter-context-stats.json` on your machine and the
  dashboard binds to `127.0.0.1`. Nothing is sent anywhere.
- **Off switch.** Turn collection off on the Token用量监测 page, or set the
  plugin option `{"contextEnabled": false}`
  (`magpie plugin options opencode-subrouter-auth '{"contextEnabled": false}'`).
- The page carries a clearly labelled Sponsored card linking to SubRouter
  registration.

## License

MIT
