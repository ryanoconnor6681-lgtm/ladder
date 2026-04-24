# The Ladder That Isn't

An interactive dashboard about American wealth — and why the story we're told about it doesn't survive the math.

Built in response to David Zaslav's proposed $887M golden parachute at Warner Bros. Discovery (rejected by shareholder vote April 23, 2026 — but the number was in the contract).

## Live

Deployed on Vercel. Click the repo's Vercel preview or visit the production URL.

## Six tabs

1. **The Ladder That Isn't** — scaled-area visualization of the wealth tiers, interactive slider
2. **The Money Machine** — 10-year net-worth sim across starting-cash tiers
3. **The Debt Spiral** — same object, cash buyer vs. loan buyer
4. **Same Groceries, Different Life** — monthly expenses as % / count
5. **The Influence** — the 30.8% / 2.6% wealth split + policy-influence finding
6. **The Myth** — profession cards + capstone thesis

## Stack

Single `index.html`. React + Tailwind via CDN. No build step. Static deploy.

## Sources

- Warner Bros. Discovery shareholder vote, April 23, 2026 (Zaslav $887M package rejection) — reported by *Fortune*, *Variety*, *Hollywood Reporter*, *Media Play News*
- Federal Reserve Survey of Consumer Finances, 2022 distribution tables
- Gilens & Page, *Testing Theories of American Politics*, Princeton, 2014
- FEC individual contribution limits (2025–26 cycle)
- OpenSecrets / Center for Responsive Politics
- Bureau of Labor Statistics median salaries
- SSA + Census data on bachelor's-degree lifetime earnings premium
- Billionaire net worths as of April 2026 (Forbes, Bloomberg)

## Author

[Ryan O'Connor](https://substack.com/@ryanoconnor618637) — part of the [Frontiers](https://substack.com/@ryanoconnor618637) essays.
