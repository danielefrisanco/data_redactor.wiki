# ⭐ RubyLLM Integration

[RubyLLM][rubyllm] is a unified Ruby client for every major LLM provider —
Anthropic, OpenAI, Gemini, Bedrock, and more — behind one API. Anything you send
a model is exactly the kind of free text that leaks secrets and PII: pasted logs,
stack traces, config snippets, customer messages, tool output an agent feeds back
in. `data_redactor` scrubs all of it before it leaves your process.

There are two ways to use them together. **Per-call** works on every version of
`ruby_llm` and is what you want today. **Transparent mode** needs `ruby_llm` 2.0,
which is not released yet — see the warning in that section before reaching for
it.

## Per-call (recommended)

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

This is the recommended approach: explicit, no patched internals, and every
filter option (`only:`, `except:`, `placeholder:`) is right there at the call
site.

See [`examples/ruby_llm.rb`][ex] for a runnable version.

## Transparent mode — redact every request automatically

> ⚠️ **Requires `ruby_llm` 2.0, which is unreleased.** `install!` hooks
> `RubyLLM::Protocol`, a class that exists only in the 2.0 development line — the
> released 1.x series assembles its request inside `Provider#complete`. On any
> `ruby_llm` you can install today, `install!` raises instead of redacting, so
> **use the per-call approach above.** (In data_redactor 0.17.1 it fails with a
> confusing `NameError: uninitialized constant RubyLLM::Protocol` rather than a
> message explaining why.)
>
> This mode is also being replaced: `ruby_llm` 2.0 ships a public
> `chat.before_request` hook, so data_redactor 0.18.0 drops the monkeypatch in
> favour of `Integrations::RubyLLM.chat` / `.attach!` / `.hook`. This page will be
> rewritten when that ships.

If you'd rather redact **every** outbound request — including the system prompt,
tool definitions, and any file contents or shell-command output an agent feeds
back as a tool result — opt into the monkeypatch:

```ruby
require "ruby_llm"
require "data_redactor/integrations/ruby_llm"

DataRedactor::Integrations::RubyLLM.install!   # once, at boot

chat = RubyLLM.chat(model: "claude-opus-4-8")
chat.ask("my card is 4111111111111111")        # sent as "my card is [REDACTED]"
```

`install!` prepends a patch onto `RubyLLM::Protocol#render` — the one point where
every provider has assembled its final request — and deep-redacts the payload
before it's posted. It:

- forwards `only:` / `except:` / `placeholder:` (pass them to `install!`),
- is **idempotent** (calling it twice is a no-op), and
- **fails fast** at `install!` if an unsupported `ruby_llm` version is loaded or
  the internal API has moved — so it never silently leaks.

See [`examples/ruby_llm_transparent.rb`][ext] for a runnable version.

## Caveats (by design)

Two things to know before choosing transparent mode:

1. **It's a monkeypatch on RubyLLM internals**, pinned to a supported version
   range. Prefer per-call `DataRedactor.redact` unless you specifically need
   transparency. We asked for a connection-middleware hook in
   [crmne/ruby_llm#765][hook]; it was declined in favour of 2.0's instrumentation
   surface, which is observe-only and cannot rewrite a payload. RubyLLM 2.0 does
   expose `chat.before_request`, which edits the rendered payload in place, and
   that is what data_redactor 0.18.0 moves onto — no patch at all.
2. **Base64 attachments** (PDFs, images, audio sent inline) and
   **URL-referenced files** are not redacted — the sensitive bytes are encoded or
   remote, so the patterns cannot see them. This is the same
   [base64 / URL limitation](FAQ#what-is-not-redacted) that applies everywhere in
   the gem.

## Which mode should I use?

| | Per-call | Transparent (`install!`) |
|---|---|---|
| Works on released `ruby_llm` | yes | **no — needs 2.0** |
| Setup | none | one line at boot |
| Coverage | prompts you wrap | every request, incl. system prompt & tool results |
| Patches internals | no | yes (pinned version range) |
| Per-call filter overrides | trivial | via `install!` defaults |
| Recommended when | you control the call sites | agents / many call sites, want a safety net |

## See also

- [Integration Guides](Integration-Guides) — Logger, Rails, Rack, Claude/OpenAI.
- [Custom Patterns & Name Patterns](Custom-Patterns-and-Name-Patterns) — teach it
  your org's internal ID formats and employee names before shipping to a model.
- [FAQ](FAQ) — thread-safety and the base64/URL limitation in full.

[rubyllm]: https://rubyllm.com
[hook]: https://github.com/crmne/ruby_llm/issues/765
[ex]: https://github.com/danielefrisanco/data_redactor/blob/main/examples/ruby_llm.rb
[ext]: https://github.com/danielefrisanco/data_redactor/blob/main/examples/ruby_llm_transparent.rb
