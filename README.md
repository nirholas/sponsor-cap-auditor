# Sponsor Cap Auditor

Sponsor Cap Auditor (the `sponsor-cap-auditor` repository) is a static browser tool that turns `key=value` lines (the built-in example is token disclosures: mintAuthority, freezeAuthority, updateAuthority, top10Allocation, bundledLaunch) into a SHA-256 hashed JSON `disclosures` object and shows its size against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/sponsor-cap-auditor/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it audits nothing and models no fee or resource caps. There is no `transactionConfig` block in this output and no paymaster, sponsor or co-signer logic: the lines you type are copied into `disclosures`, and `score` is the fixed string `review-required`. Even the built-in example is about token authorities, not sponsorship. Nothing is read from the chain.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   mintAuthority=revoked
   freezeAuthority=none
   updateAuthority=creator
   top10Allocation=18%
   bundledLaunch=false
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`security`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as a `disclosures` object, and `score: "review-required"`, a fixed string (nothing is scored or looked up on chain). Values are whatever you type.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `sponsor-cap-auditor-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not model fee or resource caps, read a paymaster or co-signer, check anything on chain, compute a score, sign or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/sponsor-cap-auditor
cd sponsor-cap-auditor
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Sponsor Cap Auditor?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that records `key=value` disclosures as a hashed JSON object with a fixed `score` label and shows how it sizes against Solana transaction v1.

### Does it model sponsor or paymaster fee caps?

No. The old tagline ("model fee and resource caps from v1 transactionConfig for paymasters and co-signers") is not implemented. The output has no `transactionConfig`, no fee arithmetic and no cap comparison. A line such as `maxFeeLamports=5000` would just be copied into `disclosures` as a string.

### What does the score field mean?

Nothing is scored. `score` is always the fixed string `review-required`, whatever you type.

### Why is the built-in example about mint authority?

The example text comes from the same template as other tools in this family and does not match the name. You can replace it with any `key=value` lines; the tool treats them all alike.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `disclosures` object (they still count toward the content hash), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/sponsor-cap-auditor&type=Date)](https://www.star-history.com/#nirholas/sponsor-cap-auditor&Date)

<!-- three.ws:growth -->
## Support the project

If sponsor-cap-auditor saves you time, **[star it on GitHub](https://github.com/nirholas/sponsor-cap-auditor)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=sponsor-cap-auditor%3A%20Turn%20key%3Dvalue%20lines%20into%20a%20hashed%20JSON%20object%20sized%20for%20Solana%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsponsor-cap-auditor) · [Share on Bluesky](https://bsky.app/intent/compose?text=sponsor-cap-auditor%3A%20Turn%20key%3Dvalue%20lines%20into%20a%20hashed%20JSON%20object%20sized%20for%20Solana%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fsponsor-cap-auditor) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsponsor-cap-auditor) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsponsor-cap-auditor&t=sponsor-cap-auditor%3A%20Turn%20key%3Dvalue%20lines%20into%20a%20hashed%20JSON%20object%20sized%20for%20Solana%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fsponsor-cap-auditor&title=sponsor-cap-auditor%3A%20Turn%20key%3Dvalue%20lines%20into%20a%20hashed%20JSON%20object%20sized%20for%20Solana%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/sponsor-cap-auditor` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/sponsor-cap-auditor/issues) or [start a discussion](https://github.com/nirholas/sponsor-cap-auditor/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/sponsor-cap-auditor)](https://github.com/nirholas/sponsor-cap-auditor/graphs/contributors)

<!-- /three.ws:growth -->
