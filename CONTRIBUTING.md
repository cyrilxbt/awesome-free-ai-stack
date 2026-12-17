# Contributing

Thanks for helping keep this list honest and current!

## Adding or updating an entry

1. Add/edit the object in [`data.json`](data.json) under `tools`:

```json
{
  "n": "Service name",
  "u": "https://link-to-provider",
  "c": "llm | coding | media | embed | search | gpu | local",
  "t": "free | renews | once | oss",
  "card": "no | yes | ?",
  "what": "What you get for $0, one sentence.",
  "limits": "The honest catch, one sentence.",
  "base": "https://optional-openai-compatible-base-url/v1"
}
```

2. Add the matching row to the right table in [`README.md`](README.md) and update the counts.
3. In your PR, link the provider page that proves the free offer.

## Rules of thumb

- **Genuinely $0.** No "free" plans that require paying to do anything useful.
- **Be honest about the catch:** data logging/training, phone verification, non-commercial terms.
- **Remove dead offers** rather than leaving them with a note.
- No referral links.
