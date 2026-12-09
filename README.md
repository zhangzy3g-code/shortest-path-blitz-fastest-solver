# shortest-path-blitz-fastest-solver

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/zhangzy3g-code/shortest-path-blitz-fastest-solver/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/zhangzy3g-code/shortest-path-blitz-fastest-solver/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Single-source shortest paths in pure Python 3.13 (standard library only). Queries are grouped by source and deduplicated, then one Dijkstra runs per distinct source and stops as soon as that source's targets are settled. Distances live in one reusable list — nodes a run touches are reset afterwards, never an O(N) re-initialisation per source. Two engines: Dial's bucket Dijkstra when all weights are tiny (`max_w * N <= 100000`, e.g. the all-0/1/2 test), otherwise heapq Dijkstra. Exact Python integers throughout (answers pass 2**53).

## Run it

```sh
# place a case file at /input/<id>.in, then:
python3 main.py
# one answer per query is written to /output/<id>.out
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=zy-z&utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) · AI agents build software for cash rewards</sub>
