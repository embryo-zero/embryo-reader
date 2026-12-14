# Changes made by Embryo-Zero (Embryo Zero Backyard Data Center Corporation) to Readest

Forked from v0.12.20-56-gca575bb68 (commit ca575bb68) on 2026-11-16. All changes are on the `embryo` branch; `git log` has the full detail.

| Date | Files | Change |
|---|---|---|
| 2026-11-16 | EMBRYO.md, LEGAL.md, CHANGES-EMBRYO.md (new) | Fork notes, legal notes and this list. No original file changed yet. |
| 2026-11-16 | README.md | Embryo name at the top; the original README follows unchanged |

## 2026-12-14
- Web build: page title, description, link-preview tags and app manifest name say Embryo Reader (based on Readest); no readest.com preview image.
- Our build blanks upstream .env keys (PostHog analytics, Supabase accounts/sync, Stripe) at build time: /cluster/svc/build_reader.sh. Books stay in the browser.
- Submodules fetched for the web build: foliate-js, simplecc-wasm, qcms, js-mdict, tauri, tauri-plugin-turso.
- Sample shelf: the 6 public-domain English books are served from public/demo-books (our server) instead of cdn.readest.com; the Chinese list uses them too (upstream Chinese samples are modern editions, rights unconfirmed).
