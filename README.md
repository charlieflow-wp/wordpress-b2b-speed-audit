# WordPress B2B Speed Audit & Technical SEO Notes

> Practical engineering notes for export manufacturing and B2B corporate websites built on lightweight native WordPress. Maintained by the [CharlieFlow](https://charlieflow.com/) engineering team (since 2020).

**Last Verified**: `2026-12-23`

---

## Contents

| Guide | Scope | Last Verified | Full Chinese Walkthrough |
| :--- | :--- | :--- | :--- |
| [guides/google-december-2026-core-update-b2b-audit.md](guides/google-december-2026-core-update-b2b-audit.md) | Official Dec 2–18 Core Update + Dec 8–9 Spam Update timeline, 4-step GSC technical audit, recovery paths & 301 protection | `2026-12-22` | [Google 12 月核心更新排查清单](https://charlieflow.com/google-december-2026-core-update-b2b-recovery/) |
| [guides/wordpress-vs-shopify-b2b-3yr-cost.md](guides/wordpress-vs-shopify-b2b-3yr-cost.md) | 3-year public USD third-party cost comparison (Shopify SaaS vs. native lightweight WordPress) for B2B inquiry sites | `2026-12-22` | [WordPress 和 Shopify 三年对比](https://charlieflow.com/wordpress-vs-shopify-b2b-foreign-trade/) |

---

## Lightweight Native WordPress Reference Demos

Stripping heavy page builders (multi-purpose themes + dozens of add-ons) significantly improves mobile Core Web Vitals (`LCP`, `INP`, `CLS`) for overseas buyers and search crawlers.

| Live Demo | Industry Pattern | Architecture | Measured HTML Payload | Live URL |
| :--- | :--- | :--- | :--- | :--- |
| **Dingfeng Precision** | Export manufacturing / CNC factory | Zero-plugin native WordPress theme | ~100 KB raw (~21.7 KB gzipped) | [demo.charlieflow.com/factory/](https://demo.charlieflow.com/factory/) |
| **Velora** | Export brand / multi-page showcase | Native block markup + lean scripts (<4 KB JS) | 19.5–21.8 KB gzipped per page | [demo.charlieflow.com/demo-velora/](https://demo.charlieflow.com/demo-velora/) |

Browse all 11 industry demos at [demo.charlieflow.com](https://demo.charlieflow.com/).

---

## Core Technical Checklists

1. **Before rebuilding after a Google Core Update**: wait ~7 days post-rollout, segment GSC by URL directory (`product` vs. `blog`) and target export country mobile rankings, and audit for silent malware injections from the Dec 8–9 Spam Update.
2. **During any WordPress migration or redesign**: export every indexed URL with impressions or backlinks from GSC first and deploy **1-to-1 single-hop 301 redirects** at the server level; verify zero leftover staging `noindex` tags.
3. **Ownership & maintainability**: keep domain registration and server accounts under the company's own credentials, deliver clean source code + `.sql` backups, and enforce automated 3-2-1 off-site backups.

## License

Documentation and checklists are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution to [CharlieFlow](https://charlieflow.com/) is appreciated.
