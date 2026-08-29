# UI Skill Blind Test

Try the blind test from the video yourself: three UI-design skills for coding agents, judged blind.

**Live site:** https://hal-shin.github.io/ui-skill-blind-test/

## How it works

Each round, three fresh, isolated agents on the same model (Claude Fable 5) got an identical design
brief. The only variable was which UI-design skill each agent was loaded with. The outputs were
blinded — comments stripped, identifying tokens scanned, and a fresh random X/Y/Z order drawn per
round.

The three rounds:

1. **SaaS landing page** — Driftwatch uptime monitoring
2. **Analytics dashboard** — Lumenlog
3. **Settings page** — Relay

Rank all three rounds best-first (your picks are saved in your browser only), and the **Reveal**
button unlocks: which skill made which, plus automated check flags (axe WCAG A/AA findings, 390px
overflow, console errors) for each candidate.

The skill identities are in this repo only in an obfuscated form, so reading the source won't
casually spoil the blind — but if you decode it on purpose, that's on you.

## Layout

- `index.html` — the judging viewer (no build, no dependencies)
- `data.json` — round metadata, briefs, check results, sealed identity maps
- `live/<round>/<X|Y|Z>.html` — the actual generated pages, served live
- `shots/<round>/<label>-<desktop|mobile|dark>.png` — full-page screenshots used for side-by-side judging

By [Hal Shin](https://www.youtube.com/@halshin_software).
