# ⚡ Founder Bottleneck Calculator

A 60-second operator tool for founders. Answer six questions and see how much of the business still runs through you, what that costs in hours and dollars each year, and the one function to hand off first.

**Live tool:** [Hugging Face Space](https://huggingface.co/spaces/flowking/founder-bottleneck-calculator) · [Direct app](https://flowking-founder-bottleneck-calculator.hf.space)

## What you get

- **Freedom Score (0–100)** with a rating tier: Sovereign Operator, Scaling Operator, Scaling Bottleneck, or Founder-Trapped.
- **Estimated annual hours trapped in the bottleneck** and **estimated annual opportunity cost**, with the math shown on screen.
- **#1 function to hand off first**, based on your biggest time drain, with three first steps: a named owner, a written decision boundary, and a weekly scorecard.
- A **Copy Summary** button.

## The six inputs

1. Annual revenue band
2. Team size
3. Weekly founder hours
4. Biggest weekly time drain
5. Daily decisions waiting on the founder
6. Last full disconnected week off

## How the estimates work

Everything is computed in your browser from your own answers. No data is stored or sent.

- **Freedom Score** = 100 − a weighted load from founder hours (up to 30 pts), daily decisions waiting on you (up to 25), time since your last full week off (up to 15), and team size (up to 10). Higher means more of the business runs without you.
- **Hours trapped** = founder weekly hours (band midpoint) × share tied to decisions waiting on you (20% to 65%, plus up to 10% if it has been a long time since a full week off, capped at 80%) × 48 working weeks.
- **Opportunity cost** = hours trapped × revenue per team working hour (revenue band midpoint ÷ team size midpoint × 2,000 hours). Revenue midpoints are $0.5M, $3M, $7.5M, $17.5M, $62.5M and $100M.

These are directional estimates, not audited figures.

## Run it locally

No build step. Open `index.html` in any browser.

```bash
git clone https://github.com/noahnuru/founder-bottleneck-calculator.git
cd founder-bottleneck-calculator
open index.html
```

## Next step

**[Discover what’s costing you your freedom. Take the free FlowAudit.](https://noahnuru.com/audit?utm_source=github&utm_medium=repo&utm_campaign=founder-bottleneck-calculator)**

## License

MIT © 2026 Noah Nuru
