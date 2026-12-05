# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/wisnugeraha/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/wisnugeraha/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: every rankable pre-token protocol in the DefiLlama snapshot, ranked by an implied value calibrated on the snapshot itself — the median market-cap / TVL of the tokenised protocols in each category (at least 4 peers, else the global median) — scaled by asymmetric 7-day growth (gains help half as much as losses hurt), a stability discount for wild weeks, saturating age with no token, and chain breadth. Each row carries an eight-step farm plan with costs and times. The dashboard is a static page: sortable board, filters, a detail view per protocol, and the peer calibration behind the model.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=nq641vzy&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
