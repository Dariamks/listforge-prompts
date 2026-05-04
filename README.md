# listforge-prompts

> The exact production prompts powering [listforge.dev](https://listforge.dev) — a free AI listing optimizer for Amazon, TikTok Shop, and Shopify sellers.
**Live app:** [listforge.dev](https://listforge.dev) · **App source code:** [Dariamks/ListForge](https://github.com/Dariamks/ListForge) · **License:** MIT

We're publishing every prompt the live tool uses, with no edits, redactions,
or "marketing version vs real version" sleight of hand. If you find a bug or
have a stronger phrasing, PRs welcome — what lands here goes straight into
production within 24 hours.

## What's in here

- [`listing-prompts.ts`](./listing-prompts.ts) — the entire prompt-engineering
  layer for ListForge:
  - `COMMON_RULES` — the universal copywriter persona + output schema contract
  - `PLATFORM_RULES` — per-platform rules for Amazon / TikTok Shop / Shopify
    (title length, bullet structure, description tone, backend-keyword policy)
  - `VARIANT_STYLE_RULES` — the three angles (`conservative`, `balanced`,
    `creative`) that make each generation produce 3 meaningfully different
    drafts instead of paraphrases
  - `LOCALE_RULES` — locale-aware output for UK / AU+NZ / CA / DE / FR / JP

## Why publish them?

Three reasons:

1. **The moat isn't the prompt.** It's the streaming UI, the 184 SEO landing
   pages, the rate-limited free tier, the locale handling, the abort/race
   correctness, the editorial guides. Anyone with 30 minutes and Claude can
   write a comparable prompt — pretending otherwise is theatre.
2. **Sellers deserve to know.** If you're going to paste your product into a
   black-box AI tool, you should be able to read exactly what's being asked of
   the model on your behalf. No hidden affiliate-link injection. No
   competitor-brand bias. No "we'll add a paid tier later that secretly gets
   the better prompt."
3. **Better prompts faster.** Sellers find issues we won't. Public iteration
   beats private iteration.

## Using these prompts yourself

You can absolutely take this file and pipe it into your own setup with
OpenAI / Anthropic / DeepSeek / a local model. The prompts are MIT-licensed.

That said, if you just want to optimize a listing right now without writing
any code:

> **[listforge.dev](https://listforge.dev)** — same prompts, free, no
> signup, no API key, with a streaming UI and 3 alternative drafts per click.

## How to contribute

PRs welcome for:

- Tighter wording / clearer instructions
- New `targetMarket` locales (currently UK / AU / CA / DE / FR / JP)
- New `VariantStyle` angles (e.g. `gift-positioning`, `B2B-procurement`)
- Forbidden-claim / policy-violation guardrails (FDA / FTC / Amazon TOS)
- Spotted hallucinations or fabricated-feature failure modes — open an issue
  with the input that triggered it

## License

MIT — see [LICENSE](./LICENSE). You can fork, embed in commercial products,
or rip it apart for parts. Attribution appreciated but not required.

---

*Maintained by the [ListForge](https://listforge.dev) team. For tool feedback
or reports: hello@listforge.dev*
