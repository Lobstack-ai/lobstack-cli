<p align="center">
  <a href="https://www.lobstack.ai/api-platform">
    <picture>
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Lobstack-ai/lobstack-cli/main/docs/banner-light.png">
      <img src="https://raw.githubusercontent.com/Lobstack-ai/lobstack-cli/main/docs/banner-dark.png" alt="Lobstack CLI. Many AI models, one terminal, every cost." width="900">
    </picture>
  </a>
</p>

# lobstack-cli

The Lobstack API from your terminal: one key for models from Anthropic, OpenAI,
Google and xAI, plus embeddings and web search, and what each call cost.

```bash
npx lobstack init
npx lobstack             # the UI
```

The npm package is `lobstack`, and the command is `lobstack`. Node 20 or newer.
No dependencies.

> npm has `lobstack` 0.1.3 today. `embed`, `search`, the `spend` windows and
> the error classes below are in 0.2.0 in this repository, which is not
> published yet.

```
 lobstack  auto                             2 calls  $0.002200  saved $0.008800
───────────────────────────────────────────────────────────────────────────────
 you explain a b-tree

 lob A B-tree keeps sorted data in a shallow, wide tree, so a lookup touches
     very few nodes even when the table is enormous. Each node holds many keys
     and many child pointers, which is what keeps the height down to three or
     four levels for tables with billions of rows.
───────────────────────────────────────────────────────────────────────────────
 model claude-haiku-4-5  asked claude-opus-5
 tokens 400/140  cost $0.001100  saved $0.004400  in 123ms
   against claude-opus-5, the model you named
›
 ^C quit   Tab model   PgUp scroll   ^L redraw   /help for the rest
```

The bottom two panes are the reason this exists. A chat window on its own is
worth nothing — every tool has one. What you cannot get anywhere else is the
price of the call you just made, pinned under the conversation, and a running
total in the corner that moves while you work.

## The UI

`lobstack` with no arguments opens it, when — and only when — there is a
terminal on both ends and a key already available. In a pipeline, in CI, or on a
first run before `init`, bare `lobstack` prints the same help it always printed,
which is also the screen that tells you to run `init`. `lobstack tui` asks for it
by name and is the stable spelling for a script or a shortcut.

### Keys

| | |
|---|---|
| `Enter` | send |
| `\` at end of line | keep typing on a new line. `Alt+Enter` too, where the terminal sends it |
| `Ctrl+C` | cancel a streaming answer; quit when nothing is streaming |
| `Ctrl+D` | quit on an empty line |
| `Tab` | complete a slash command, or open the model picker on an empty line |
| `Up` / `Down` | walk back through what you sent |
| `PgUp` / `PgDn` | scroll the transcript. `Esc` returns to the live tail |
| `Ctrl+L` | repaint, for when something else wrote over the screen |
| `Ctrl+A` `Ctrl+E` `Ctrl+U` `Ctrl+K` `Ctrl+W` | the readline edits you already know |

Shift+Enter is not bound: most terminals send nothing a program can tell apart
from a plain Enter, and promising a key that silently does the wrong thing is
worse than not having it.

### Commands

| | |
|---|---|
| `/model [name]` | set the model, or open the picker |
| `/models` | what the API will serve, with prices. `auto` is Astacor, the automatic choice. It is first, priced `—` because it costs whatever it picks |
| `/spend [days]` | what you have actually spent, from the usage API |
| `/receipt` | every field of the last receipt, verbatim, plus the session tally |
| `/proxy [port]` | serve the OpenAI-compatible endpoint from this process |
| `/new` | forget the conversation, keep the session totals |
| `/clear` | clear the screen, keep the conversation |
| `/help` `/quit` | |

`/proxy` is the one worth knowing about. Point Cursor or Aider at the port it
prints and every call those tools make appears in this transcript with its
price, in the same running total as what you type by hand.

## Every terminal, and every way out of one

The UI is the interesting case; the boring ones are where a TUI usually breaks.

| | |
|---|---|
| Piped or redirected | Never draws. `echo "hi" \| lobstack > out.txt` treats stdin as the prompt and puts the answer, and only the answer, in the file. |
| Keyboard in, file out | `lobstack tui > log.txt` runs a plain prompt loop: answers on stdout, prompts and receipts on stderr, so the file stays clean. |
| `TERM=dumb` | A dumb terminal has no cursor addressing, so a full-screen frame is not a degraded experience, it is garbage. Same plain loop, and it says why. |
| `NO_COLOR` | No escapes at all. The colour depth is a number — 0, 16, 256, or truecolour — and the frame is assembled the same way at every one of them. |
| No UTF-8 locale | Box drawing falls back to `-` and `>`. Force it with `LOBSTACK_ASCII=1`. |
| Resize | `SIGWINCH` drops the diff baseline and repaints whole, because every row's content depends on the width. |
| Narrow | 40 columns is the width it aims at. Below that the layout stacks instead of tabulating, and a figure is never truncated — `$0.004400` clipped to `$0.004` is not a shorter number, it is a wrong one, so labels and then whole fields drop first. |
| Short | Rows go to the receipt before the transcript. You can scroll back for history; you cannot scroll back for a price you never saw. |
| Ctrl+C, SIGTERM, SIGHUP, a crash | The terminal comes back. Every exit path — including `process.exit` from anywhere and an uncaught throw — runs the same restore, and a crash still prints its stack. |

`--force` draws the UI where `isTTY` says there is no terminal but a person is
watching anyway: a wrapper, `docker run` without `-t`, an unusual runner.

Mouse reporting is never switched on. It breaks click-to-select in JetBrains and
in some tmux configurations, and a process that dies before disabling it leaves
your shell reading mouse packets as keystrokes. Nothing here needs a mouse.

## Commands outside the UI

| | |
|---|---|
| `lobstack init` | Save a key to `~/.lobstack/config.json`, mode 0600. Verifies it before writing. |
| `lobstack chat "<prompt>"` | One call, streamed. Answer to stdout, receipt to stderr, so `> out.txt` gives you the answer alone. |
| `lobstack embed "<text>"` | One embeddings call. Prints the vector length and the first few values; `--json` prints the whole response. Text can also come in on stdin. |
| `lobstack search "<query>"` | One web search. Prints title, URL and snippet per result. Priced per search, not per token. |
| `lobstack models` | What the API will serve, with prices per million tokens. `auto` is Astacor, the automatic choice; it leads the list with no price of its own; embedding models are listed last and labelled `embedding`. Also public at <https://www.lobstack.ai/models>. |
| `lobstack spend` | What you have spent: the billing ledger's total, the same figure the Console shows, with routing savings as two separate figures. Needs a key with the `usage:read` scope. |
| `lobstack proxy [--port 8787]` | A local OpenAI-compatible endpoint. |

### Options per command

| | |
|---|---|
| `--model <id>` | `chat`: default `auto`, where Astacor picks the model. `embed`: `text-embedding-3-small` (default; `auto` means the same) or `text-embedding-3-large`. |
| `--dimensions <n>` | `embed`: shorten the vector. At most the model's own length (1536 small, 3072 large). |
| `--count <n>` | `search`: results, 1 to 10. Default 5. Fewer may come back. |
| `--range <r>` | `spend`: `month`, `1d`, `7d`, `14d`, `30d`, `90d` or `365d`. Default `7d`. `month` is the UTC calendar month to date, the Console's default. A window longer than your plan's history starts where the history does. |
| `--days <n>` | `spend`: shorthand for `--range <n>d`. A number the API does not serve is refused rather than silently answered as 7 days. |
| `--group-by <g>` | `spend`: `day`, `model`, `key`, `agent`, `provider`, `mode`, `client` or `app`. Default `model`. `client` is the client tag; `app` is the calling application. |
| `--client <tag>` | `spend`: only calls made for this client tag. `__untagged__` selects calls with none. |
| `--tag <client>` | `chat`, `embed`, `search`: the client tag the call is for, sent as `x-lobstack-client-tag`. A tag set on the API key itself wins. |

Global flags: `--key`, `--base`, `--json`, `--force`.
`LOBSTACK_API_KEY` and `LOBSTACK_BASE_URL` win over the saved config.

### What embed and search cost

Both answer in one JSON body, so the price comes from the `x-lobstack-cost-usd`
response header rather than a stream frame, and is printed on stderr the same
way a chat receipt is. An empty header means the call could not be priced, and
prints `unpriced`, never `$0`.

- **Embeddings** are metered on input tokens at the model's rate
  (`lobstack models` shows it). They run on OpenAI models only and are never
  routed: vectors from different models are not comparable.
- **Web search** is priced per search: Brave's published price inside your
  plan's included usage and on the Free plan's credit, and that price times the
  Lobstack rate past it. See <https://www.lobstack.ai/docs/gateway/search>. The
  same query within ten minutes may come from a short cache; that answer says
  `cache hit` and costs nothing.

## Errors

Every failure prints the API's message, the status, the error class and, where
the API sent one, its `error_code`, then one line saying what to do:

```
error monthly allowance exhausted [402 quota ALLOWANCE_EXHAUSTED] (request 8f2b1e0c-...)
  The plan allowance and credit are used. Top up or upgrade in Console > Billing.
```

| Class | Status | Retry? |
|---|---|---|
| `auth` | 401, 403 | No. Fix the key or its scopes. |
| `quota` | 402, 429 | 402 no; 429 yes, after the `Retry-After` the hint quotes. |
| `validation` | 400, 409, 422 | No. Fix the request. |
| `provider` | 502, 503, other 5xx | Yes, with backoff. A search 503 `SEARCH_UNAVAILABLE` means use another search. |
| `timeout` | 408, 504 | Yes. The first attempt may have completed. |
| `internal` | 500 | Once, then report the request id. |

The full list of codes is at <https://www.lobstack.ai/docs/gateway/errors>.

## The proxy

```bash
lobstack proxy
```

```
Listening on http://127.0.0.1:8787/v1  -> https://www.lobstack.ai

Point any OpenAI-compatible tool at it:
  OPENAI_BASE_URL=http://127.0.0.1:8787/v1
  OPENAI_API_KEY=anything
```

Change one base URL in Cursor, Aider, Continue, or anything else with an
OpenAI-compatible setting, and every call it makes goes through Astacor and
lands in your Console — with a line per request telling you what it cost. The
tool never sees your Lobstack key; this process holds it.

It binds loopback only. This is a process that holds a credential and answers
unauthenticated requests, so anything that can reach the port can spend your
money.

## Notes on three things that look like details

**Zero dependencies, including the UI.** `fetch`, `node:http` and
`node:readline` are all in the runtime, so `npx lobstack` starts immediately
rather than resolving a tree first — and there is no supply chain between your
key and us. That did not change to add a full-screen interface: `node:readline`
already has the escape-sequence decoder, and the rest is nine escape sequences
written out by hand in `src/tty.mjs`, with a comment on each about why the
conservative one was chosen over the clever one. A process holding an
`lsk_live_` credential does not get to pull a dependency tree to draw a box.

**The bare domain is corrected, out loud.** `lobstack.ai` redirects to
`www.lobstack.ai`, and [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110#name-redirection-3xx)
requires every HTTP client to drop `Authorization` when a redirect changes host.
Point `--base` at the apex and you would get "missing credentials" while holding
a perfectly good key. So the CLI rewrites it and prints a line saying it did,
because a silent fix teaches you nothing about why your own code will fail the
same way.

**Text from a model is sanitised before it is drawn.** A completion is
attacker-influenced text about to be pasted into a terminal. Left alone, an
`ESC[2J` inside an answer wipes the frame and an OSC sequence rewrites your
window title. Escapes are removed, not rendered.

## Cost is read, never computed

The Lobstack API puts the price on the final SSE frame under `x_lobstack`, because on
a streamed response the headers are written before the provider has counted a
token. This CLI reads that number. It does not multiply token counts by a
bundled rate card — our own desktop client did exactly that, and printed
`$0.00` for three months next to a correct invoice, because its copy of the
rate card knew six models and the API serves several times that.

That is also why the UI shows no running dollar figure *during* a stream. Until
the last frame lands there is no price to show, so it shows elapsed time and how
much text arrived, and says the price is still coming.

Three rules follow, and they hold on every screen:

- `cost_usd` is `null`, never `0`, when the API could not price a call. That
  prints `unpriced`. A zero renders as "free", and writing off a real charge is
  the most expensive way to be wrong about money. A session whose calls were all
  unpriced shows `unpriced` as its total, not `$0.000000`; a session with some of
  each shows the priced total and counts the rest out loud — `+1 unpriced`.
- `saved` means Astacor beat the price of a model **you named**. `vs ceiling` means you
  sent `auto` and the API measured against the priciest model your plan
  allows. `baseline_reason` says which, the receipt says which, and the two are
  separate running totals that are never added together.
- No figure is ever truncated to fit.

## Configuration

| | |
|---|---|
| `~/.lobstack/config.json` | Where `lobstack init` saves the key, mode 0600. |
| `LOBSTACK_API_KEY` | The key. Wins over the saved config. |
| `LOBSTACK_BASE_URL` | The site the CLI talks to. Default `https://www.lobstack.ai`; the API itself is at `https://www.lobstack.ai/api/gateway/v1`. |
| `LOBSTACK_ASCII=1` | Draw with plain ASCII. |
| `NO_COLOR` | No colour escapes. |

## Get a key

<https://www.lobstack.ai/start>. A new, verified account gets $5 of credit for
30 days to start, with no card and no monthly plan needed.

## Development

```bash
node src/index.mjs --help
npm test        # node --test against a fake gateway
```

A `v*` tag publishes to npm from CI.

## License

MIT

## Links

- [lobstack.ai](https://www.lobstack.ai)
- [CLI docs](https://www.lobstack.ai/docs/cli) · [API docs](https://www.lobstack.ai/docs/gateway) · [Docs](https://www.lobstack.ai/docs)
- [Download the Lobstack app](https://www.lobstack.ai/download)
