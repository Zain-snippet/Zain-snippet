### Shahzain Nadeem - Python & Rust

I build automation tools, APIs and backend systems. I care most about what happens when something fails: a timeout after the server accepted the request, a crash between writing state and writing the log, a provider that returns a different schema than last week.

Most of my work is small, self-contained and tested. Each repository below states what it does **and what it does not do**.

---

### Projects

| Project | Stack | What it is | The interesting part |
|---|---|---|---|
| [trading-engine-rs](https://github.com/Zain-snippet/trading-engine-rs) | Rust · Tokio · serde · reqwest · SQLite | Backtesting + Binance Spot **Testnet** execution | Order intent is written with a deterministic client ID *before* submission, so an ambiguous timeout is reconciled instead of retried. Atomic state, journal outbox, startup reconciliation against exchange balances |
| [discord-community-scout](https://github.com/Zain-snippet/discord-community-scout) | Rust · Axum 0.8 · SQLite · OAuth 2.0 PKCE · Docker | Local-first research tool for public communities | One binary serves API + static frontend. Three-way sync merge with a conflict UI. ARM64 container build in CI |
| [Python-Based-IOC-enrichment-pipeline](https://github.com/Zain-snippet/Python-Based-IOC-enrichment-pipeline) | Python · REST · STIX 2.1 | Enrichment for IPs, domains, hashes, URLs | Three disagreeing provider schemas normalized into one explainable verdict, exported as a valid STIX 2.1 bundle |
| [cyner_predictor](https://github.com/Zain-snippet/cyner_predictor) | Python · PyTorch · Transformers (DeBERTa-v3) | Attacker-group + malware attribution from threat reports | Multi-label transformer with MITRE-aware label canonicalization, abstention below a confidence floor, and drift-aware evaluation |
| [website-weakness-scanner](https://github.com/Zain-snippet/website-weakness-scanner) | Python · BeautifulSoup · CLI | Security-hygiene checks for headers, cookies and forms | Three independent analyzers with error isolation, so one failure does not hide the others |

---

### Measured, not claimed

| Check | Result | Notes |
|---|---|---|
| Rust release-build throughput | 2.86-3.10M candles/sec | Single development machine |
| 15,125-candle BTC backtest | ~4.9 ms | Release build, no network |
| CI on every push | `cargo fmt --check`, Clippy `-D warnings`, full test suite | Failing on warnings is deliberate |
| Python <-> Rust parity | Golden tests against the original Python strategy | Catches silent behaviour drift |

---

### How I work

1. **Contract first.** Inputs, outputs, failure states, definition of done - before code.
2. **Tests for the changed paths**, not for the happy path only.
3. **A failure demo.** Anything that touches real data gets one deliberate failure shown.
4. **Written limits.** If execution is only simulated, the README says so.

---

### Honest status

- The trading engine runs against Binance **Spot Testnet only**. No live order has been submitted; execution paths are covered by tests and simulation.
- The Discord app is **not publicly deployed**, and the live Google OAuth flow has not been exercised with real credentials.
- The IOC pipeline depends on provider **free-tier quotas**; caching and batch mode are not implemented.
- The security scanner is a **hygiene checker**, not a penetration test.

I would rather list four limits than have someone discover them.

---

### Currently

- Writing a write-up on reconciling ambiguous exchange responses without duplicate orders.
- Looking for part-time or fixed-scope work in automation, API integration and Rust services.
- Open to reviewing small Rust or Python PRs.

**Contact:** [GitHub](https://github.com/Zain-snippet) · [LinkedIn](https://www.linkedin.com/in/shahzain-nadeem-00b284229)

---

<sub>Python · Rust · Axum · Tokio · SQLite · Docker · REST APIs · STIX 2.1 · DeBERTa · CLI tooling</sub>
