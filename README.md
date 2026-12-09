# Shortest Path Blitz — single-source shortest paths (Python 3.13, stdlib only)

`main.py` reads one case from `/input/<id>.in` (or `$MAKEFUN_INPUT_DIR`)
and writes one answer per query to `/output/<id>.out` (or `$MAKEFUN_OUTPUT_DIR`).

Approach: group queries by source, deduplicate `(s, t)` pairs, run one
Dijkstra per distinct source, stop as soon as that source's targets are
settled. Distances live in one reusable list (touched nodes are reset
after each run, never an O(N) re-init per source). Two engines: Dial's
bucket Dijkstra when all weights are tiny (`max_w * N <= 100000`, e.g.
the all-0/1/2 test), otherwise heapq Dijkstra. Exact Python ints
throughout (answers pass 2**53).
