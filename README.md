# Ghostspec Template Repository

Use this template to publish your own scrubbed [Ghostspec](https://ghostspec.ai) directly on GitHub—no central registry needed.

> **Intended use:** Only publish specs for tools **you created yourself** (or are authorized to share) that you **want to make accessible to the world**. Always read the generated `.ghostspec.json` before pushing.

## Publish in 4 steps

1. Click **Use this template** to create a public GitHub repo.
2. Replace `example.ghostspec.json` with your scrubbed `<slug>.ghostspec.json` after verifying locally:
   ```bash
   uvx ghostspec validate <slug>.ghostspec.json --online
   uvx ghostspec scrub <slug>.ghostspec.json
   shasum -a 256 <slug>.ghostspec.json > SHA256SUMS
   uvx ghostspec render <slug>.ghostspec.json -o SPEC.md
   ```
3. Add the GitHub repository topic **`ghostspec`** (Settings → Topics) so your spec appears automatically on **[ghostspec.ai/explore](https://ghostspec.ai/explore)** and `gh search repos --topic ghostspec`.
4. Pin a 40-char commit SHA + file SHA-256 in your README for adopters:
   ```bash
   uvx ghostspec fetch \
     https://raw.githubusercontent.com/<owner>/<repo>/<commit-sha>/<slug>.ghostspec.json \
     --sha256 <file-sha256> -o <slug>.ghostspec.json
   ```

[Ghostspec CLI (MIT)](https://github.com/ghostspec-ai/ghostspec) · [Explore](https://ghostspec.ai/explore) · [Discord](https://ghostspec.ai/discord) · [@ghostspecai](https://x.com/ghostspecai)
