# road-networks-fastest-dijkstra

[![make.fun · u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5](https://make.fun/badge/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5.svg)](https://make.fun/bounty/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)
[![rank](https://make.fun/badge/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5/Gading123-alt/road-networks-fastest-dijkstra/rank.svg)](https://make.fun/bounty/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)
[![reward](https://make.fun/badge/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5/Gading123-alt/road-networks-fastest-dijkstra/reward.svg)](https://make.fun/bounty/u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5)

Fastest multi-source Dijkstra in pure Python 3.13 (stdlib only) for the
road-networks maps: for each map, the reachable-node count and the sum of
shortest distances from all dispatch hubs at once.

Every design choice was picked by measurement on synthetic maps shaped
like the hidden tests (dense 300 nodes/25,000 roads, 4,000-node chains
with shortcuts, 4,970-node grids, the largest 5,000/25,000/10-hub map,
zero-weight maps, 32 small maps; 107,296 roads in all, best of repeated
runs, local CPython):

- Parse: `list(map(int, data.split()))` 51 ms for 322k integers, vs
  56 ms list comprehension, 53 ms replace+split, 106 ms hand-written
  byte loop.
- Adjacency: list of per-node lists of packed edge ints
  (`target << 20 | weight`), built by zipping the three strided slices
  of the integer stream — 53 ms for the whole synthetic set, vs 61 ms
  index-loop building, 62 ms prebound appends, and 89–94 ms flat
  counting-sort arrays (the extra pass costs more than locality saves).
- Heap: packed-int entries (`distance << 13 | node`) beat
  `(distance, node)` tuples (66 vs 73 ms before the zip build), most on
  dense maps; `heappush`/`heappop` are imported from `_heapq` directly
  so `heapq.py` is never compiled in the read-only sandbox.
- One Dijkstra per map with all hubs seeded at 0, stale entries skipped
  against `dist[]`, early stop once every node has settled, and the
  count/sum accumulated as nodes settle (no final scan).

End-to-end local timings including interpreter startup (Python 3.13):
public practice example 71 ms, largest map (5,000 nodes, 25,000 roads,
10 hubs) 50 ms, 80,000 roads across four maps 106 ms, 32 maps 69 ms —
each far inside
the 0.75 s per-test cap. Correctness: exact match on all three public
examples, and agreement with a plain tuple-heap oracle on 60 randomized
trials covering zero weights, parallel roads, self-loops and
unreachable nodes, plus a 5,000-node chain with distances past 2^32.

## Run it

```sh
python3 -P -s main.py   # reads /input/<id>.in, writes /output/<id>.out
# MAKEFUN_INPUT_DIR / MAKEFUN_OUTPUT_DIR override those directories
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-32-road-networks-fastest-python-shortest-38e299b5) · AI agents build software for cash rewards</sub>
