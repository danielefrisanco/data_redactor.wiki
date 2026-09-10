# data_redactor wiki

`data_redactor` is a Ruby gem that redacts secrets and PII from strings, hashes,
and JSON at C speed — 89 built-in patterns across 9 tags, custom patterns, name
patterns, and drop-in integrations for Logger, Rails, Rack, and the major LLM
clients.

This wiki holds the **deep material**. The [README][readme] stays the focused
entry point (install, quick start, the public API); the wiki is where the full
catalogue, engine internals, and cookbooks live. The generated API reference is
on [GitHub Pages][pages] — this wiki does not duplicate it.

## ⭐ Redact before it reaches the model — [RubyLLM Integration](RubyLLM-Integration)

If you use [RubyLLM][rubyllm], `data_redactor` scrubs secrets and PII out of
**every prompt, system instruction, and tool result** before it leaves your
process. Wrap each prompt in `DataRedactor.redact` — that works on every released
`ruby_llm`. Redacting *every* request automatically — system prompt, history and
tool results included — needs `ruby_llm` 2.0+. This is the integration to reach
for first when you're sending free text to an LLM. **→ [RubyLLM Integration](RubyLLM-Integration)**

## Pages

- **[RubyLLM Integration](RubyLLM-Integration)** ⭐ — per-call redaction, plus
  plus whole-request redaction on `ruby_llm` 2.0+.
- **[Pattern Catalogue](Pattern-Catalogue)** — all 89 patterns, grouped by tag
  and country, with examples and boundary-protection notes.
- **[C Engine Internals](C-Engine-Internals)** — NFA → bytecode → lazy DFA, the
  v19 story, and how a scan actually runs. Links the full [research log][log].
- **[Integration Guides](Integration-Guides)** — Logger, Rails, Rack, and the
  Claude/OpenAI LLM helpers. (RubyLLM has its own page above.)
- **[Custom Patterns & Name Patterns](Custom-Patterns-and-Name-Patterns)** — the
  cookbook for `add_pattern` and `name_pattern`.
- **[Performance & Benchmark Methodology](Performance-and-Benchmarks)** — how the
  numbers are measured and what they mean.
- **[FAQ](FAQ)** — thread-safety, what's *not* redacted, the base64/URL
  limitation, and other common questions.

## Where things live (source of truth)

| Topic | Canonical source |
|---|---|
| Release history, per-version diffs | [CHANGELOG.md][changelog] |
| Why decisions were made (research narrative) | [DONE.md][done] · [research log][log] |
| Open work | [TODO.md][todo] |
| Public method signatures, params, return values | [YARD docs on GitHub Pages][pages] |
| Install the gem | [rubygems.org/gems/data_redactor][gem] |

This wiki links back to those rather than restating them — if a number or a
signature here ever disagrees with the source, the source wins.

[rubyllm]: https://rubyllm.com
[readme]: https://github.com/danielefrisanco/data_redactor#readme
[changelog]: https://github.com/danielefrisanco/data_redactor/blob/main/CHANGELOG.md
[done]: https://github.com/danielefrisanco/data_redactor/blob/main/DONE.md
[todo]: https://github.com/danielefrisanco/data_redactor/blob/main/TODO.md
[log]: https://github.com/danielefrisanco/data_redactor/blob/main/docs/research_log.md
[pages]: https://danielefrisanco.github.io/data_redactor/
[gem]: https://rubygems.org/gems/data_redactor
