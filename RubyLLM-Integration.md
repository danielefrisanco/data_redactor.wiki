# ⭐ RubyLLM Integration

[RubyLLM][rubyllm] is a unified Ruby client for every major LLM provider —
Anthropic, OpenAI, Gemini, Bedrock, and more — behind one API. Anything you send
a model is exactly the kind of free text that leaks secrets and PII: pasted logs,
stack traces, config snippets, customer messages, tool output an agent feeds back
in. `data_redactor` scrubs all of it before it leaves your process.

There are two ways to use them together. **Per-call** works on every version of
`ruby_llm`. **Whole-request** redaction rides RubyLLM's public `before_request`
hook and covers what per-call cannot reach — the system prompt, the history, and
tool results.

## Per-call

RubyLLM takes plain strings, so wrap each prompt — and any `with_instructions`
system prompt — in `DataRedactor.redact` before passing it to `ask`. No extra
integration required:

```ruby
require "ruby_llm"
require "data_redactor"

chat = RubyLLM.chat(model: "claude-opus-4-8")
chat.with_instructions(DataRedactor.redact("You are a support agent for ACME Corp."))

user_input = "My card is 4111 1111 1111 1111 and my email is alice@example.com"
chat.ask(DataRedactor.redact(user_input))
# the model receives: "My card is [REDACTED] and my email is [REDACTED]"
```

Explicit, and every filter option (`only:`, `except:`, `placeholder:`) is right
there at the call site. See [`examples/ruby_llm.rb`][ex] for a runnable version.

## Every request — the `before_request` hook

> **Requires `ruby_llm` 2.0+** (verified against `2.0.0.rc2`) and
> **`data_redactor` 0.18.0+**. `ruby_llm` 1.x has no request hook at all — use
> per-call redaction there.

`chat.before_request { |payload| ... }` hands a callback the fully rendered
request payload just before it is posted, and discards what the callback returns,
so hooks edit the payload in place. **Nothing is monkeypatched.** Three entry
points, ordered by how little you have to do:

### 1. Build a chat that redacts

```ruby
require "ruby_llm"
require "data_redactor/integrations/ruby_llm"

chat = DataRedactor::Integrations::RubyLLM.chat(model: "claude-opus-4-8")
chat.ask("my card is 4111111111111111")   # sent as "my card is [REDACTED]"
```

A drop-in for `RubyLLM.chat`: every argument is forwarded and you get a real chat
back, so the fluent API keeps working. Filters go alongside RubyLLM's own
arguments — `chat(model: "gpt-5.4", only: [:financial], placeholder: :tagged)`.

### 2. Attach to something you were handed

```ruby
DataRedactor::Integrations::RubyLLM.attach!(chat_or_agent_or_record, only: [:financial])
```

`attach!` finds the chat inside whatever you pass — a `RubyLLM::Chat`, an
`Agent`, or an `acts_as_chat` record — and returns your object so calls chain.

### 3. The callback itself

```ruby
chat.before_request(&DataRedactor::Integrations::RubyLLM.hook)
```

Use it when you want the redactor alongside your own hooks. They run in
registration order on the same Hash.

### Agents

An agent keeps the chat you hand it, so the tidiest spelling needs nothing
special:

```ruby
chat  = DataRedactor::Integrations::RubyLLM.chat(model: "claude-opus-4-8")
agent = SupportAgent.new(chat: chat)
```

Agents are where this matters most. An agent reads a file or runs a command, and
that output is inlined into the **next** request as a tool result — text the user
never typed, which per-call redaction cannot reach.

See [`examples/ruby_llm_hook.rb`][ext] for a runnable version.

## What it covers

Everything that is a String in the rendered request, for every provider: the user
prompt, the system prompt, the whole history, tool definitions, **tool-call
arguments**, and **tool results**. Conversation *compaction* requests run the
hooks too, so the history a summarisation call sends is redacted as well.

Redaction applies to the rendered payload and nothing is persisted — your stored
conversation keeps its original text. This scrubs the wire, per request.

## Caveats (by design)

1. **It's per chat.** RubyLLM has no global callback registry, so a chat you
   neither built with `.chat` nor passed to `attach!` is not redacted.
2. **Chat only.** Embeddings, moderation, image generation and transcription do
   not run request hooks.
3. **The `model` key is skipped by default** (`skip_keys:`). Dated model ids such
   as `claude-haiku-4-5-20251001` end in eight digits, which the national-ID
   patterns match, and a provider rejects a redacted model id. Pass
   `skip_keys: [:model, :metadata]` to protect more, or `skip_keys: []` to redact
   everything. It stays a denylist: anything unlisted is still redacted, so an
   unfamiliar provider field cannot leak silently.
4. **A digits-only tool-call id would be redacted.** `_` counts as a boundary, so
   `toolu_012345678` matches a national-ID pattern and would break the
   `tool_use_id` correlation the provider validates. Anthropic and OpenAI mint
   mixed alphanumeric ids (`toolu_01A09q…`, `call_abc123…`), which are untouched;
   add `:id` to `skip_keys:` if that ever changes.
5. **Base64 attachments** (PDFs, images, audio sent inline) and
   **URL-referenced files** are not redacted — the sensitive bytes are encoded or
   remote, so the patterns cannot see them. Same
   [base64 / URL limitation](FAQ#what-is-not-redacted) as everywhere in the gem.

## Which should I use?

| | Per-call | `before_request` hook |
|---|---|---|
| `ruby_llm` needed | any | 2.0+ |
| Setup | none | one line per chat |
| Coverage | prompts you wrap | every request: system prompt, history, tool definitions, tool-call arguments, tool results |
| Patches internals | no | no |
| Filter overrides | at the call site | per chat, at `chat` / `attach!` / `hook` |
| Reach for it when | you control the call sites | agents, many call sites, or you want a safety net |

## Upgrading from 0.17.x

`DataRedactor::Integrations::RubyLLM.install!` is gone. It prepended
`RubyLLM::Protocol#render`, an internal that exists in no stable `ruby_llm`
release, so it never worked outside the 2.0 release candidates. Replace it:

```ruby
DataRedactor::Integrations::RubyLLM.install!          # removed — raises
DataRedactor::Integrations::RubyLLM.chat(model: ...)  # build a redacting chat
DataRedactor::Integrations::RubyLLM.attach!(target)   # or attach to an existing one
```

The monkeypatch existed only because RubyLLM had no public seam to rewrite a
request. We asked for one in [crmne/ruby_llm#765][hook]; it was declined in favour
of 2.0's instrumentation surface, which is observe-only. `before_request` — added
in 2.0 — does the job properly, which is why the patch is gone rather than pinned.

## See also

- [Integration Guides](Integration-Guides) — Logger, Rails, Rack, Claude/OpenAI.
- [Custom Patterns & Name Patterns](Custom-Patterns-and-Name-Patterns) — teach it
  your org's internal ID formats and employee names before shipping to a model.
- [FAQ](FAQ) — thread-safety and the base64/URL limitation in full.

[rubyllm]: https://rubyllm.com
[hook]: https://github.com/crmne/ruby_llm/issues/765
[ex]: https://github.com/danielefrisanco/data_redactor/blob/main/examples/ruby_llm.rb
[ext]: https://github.com/danielefrisanco/data_redactor/blob/main/examples/ruby_llm_hook.rb
