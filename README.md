# 4-Bit Planar 4-Coloring Solver

[繁體中文](README.zh-TW.md) · [Try the online challenge](https://justnicheng-tech.github.io/four-color-solver/)

This browser-based experiment uses a four-bit mask to track the available colors at each vertex. It tests whether local inference and color-selection rules can complete a planar graph coloring without backtracking.

## How the solver proceeds

1. **Set the outer face and I vertex.** The three corners in `outer` form the outer triangle. The interior vertex `i` is adjacent to all three corners. These four vertices are pairwise adjacent, so their starting colors can be fixed to four distinct labels. Given a verified outer triangle `ABC`, the app can add a vertex `T` outside it, join `T` to all three corners, and use `ABT` as the new outer triangle with `C` as the I vertex. All original edges are retained.
2. **Eliminate candidate colors.** An unresolved vertex starts with mask `1111`. A fixed neighbor eliminates its color from that mask. With one-layer probing enabled, the solver assumes a candidate color and propagates the constraints. If a mask reaches `0000`, the assumed color is eliminated.
3. **Continue when inference stalls.** If every unresolved vertex has exactly two candidates, the remaining constraints can be passed to 2-SAT. Otherwise, the solver can select a vertex with the most unresolved neighbors, favor the color of the third outer vertex or choose a surviving color at random, and resume propagation.

### 2-SAT via Boolean matrix squaring

**ChatGPT proposed adapting Boolean reachability to the solver's 2-SAT stage and implemented the matrix demo.** Once each unresolved vertex has exactly two candidate colors, one Boolean variable represents its choice. A forbidden same-color pair gives a binary clause and two directed implications.

Let $A$ be the adjacency matrix of the implication graph and $m$ its number of literals. For $m\geq 1$, the reachability matrix is

$$
R=(I\lor A)^{m-1}.
$$

Matrix multiplication uses AND along each path and OR across alternative paths. Starting with $I\lor A$, repeated squaring doubles the maximum path length covered at each step. The calculation can stop when the matrix stops changing or covers paths of length at least $m-1$. If a literal and its negation can each reach the other, the remaining 2-SAT instance is unsatisfiable. Otherwise, the implication closure can be used to construct a valid assignment.

The standalone matrix demo shows these steps. In the 11-vertex example, the state immediately after merging the two drafts still has vertices with three candidates. The $V_7=3$ branch can be completed with 2-SAT. In the $V_7=4$ branch, fixing $V_9$ to either 2 or 3 also yields a 2-SAT instance. The benchmark's draggable demo shows the resulting coloring and checks all 27 edges.

### Full-Field Contradiction Matrix

During inference, the engine combines standard neighbor mask elimination with a **Full-Field Contradiction Matrix** that brings vertices with **2, 3, and 4** candidates into deduction to accelerate pruning and convergence:

1. **2-SAT Matrix Closure**
   - Builds an implication matrix for vertices that currently have exactly `2` candidate colors, and computes its transitive closure through iterative matrix operations.
   - If a bidirectional contradiction occurs (an option implies its own negation), the current branch is marked unsatisfiable; if a one-way implication is found, the corresponding color is locked in; if all remaining vertices are binary choices without contradiction, the solver can complete directly.

2. **Joint Contradiction Pruning for 3- / 4-Candidate Vertices**
   - While vertices with `3` or `4` candidates (such as `1111`) remain, the engine tests each live color bit of undecided vertices in turn: it temporarily restricts that vertex to a single bit on a cloned mask state and alternates between neighbor mask elimination and one-way locking from the 2-SAT matrix.
   - If `0000` or a bidirectional matrix contradiction is reached during the test, the assumed bit is invalid and immediately removed from the original vertex mask (reducing 4 candidates to 3, or 3 candidates to 2).

3. **Role and Limitations**
   - **Role**: Acts as a combined inference step of contradiction probing and 2-SAT matrix closure rather than a single linear-algebraic formula that solves 3- or 4-color choices all at once.
   - **Cost**: Because it runs cloned simulations across multiple candidate bits, the number of probe evaluations per step grows with vertex count and wider candidate masks.

## Public challenge

- **Batch benchmark.** The default batch generates 200 random planar triangulations and reports the zero-backtracking completion rate. The generator repeatedly inserts a vertex into a triangular face, so the results describe graphs sampled by that procedure.
- **Custom graph.** Paste an edge list to have the app look for a verifiable triangular outer face and add an outer vertex if needed. You can also provide `outer`, `i`, and `start` explicitly. The edge bound, `K5` subgraph check, and starting-color check catch some invalid inputs. Confirm planarity separately when reporting a case.
- **Report a dead end.** If a valid planar graph reaches mask `0000` in strict zero-backtracking mode, share the graph link, solver settings, and exported steps. For a randomized run, include the original step log. The link loads the graph, and a new run may make different choices.

A counterexample here concerns the **zero-backtracking strategy**. It shows that a particular sequence of choices reached a dead end. The Four-Color Theorem concerns the existence of at least one valid four-coloring.

### JSON input

Supply only the edges to let the app try to choose the starting configuration.

```json
{"edges":[["A","B"],["B","C"],["C","A"]]}
```

You can also supply the outer triangle, I vertex, and starting colors. This is a complete four-vertex example.

```json
{
  "name": "Four-vertex starting configuration",
  "outer": ["A", "B", "T"],
  "i": "C",
  "edges": [["A","B"], ["A","C"], ["A","T"], ["B","C"], ["B","T"], ["C","T"]],
  "start": {"A":1, "B":2, "C":3, "T":4}
}
```

## Credits

- **Project author** originated the I-vertex, outward-extension, and interior-vertex ideas and led the design of the starting conditions, vertex-selection strategies, and public challenge.
- **ChatGPT** helped formalize and check the I-vertex and outward-extension rules, analyze the flaw in Kempe’s argument, verify an alternative recoloring on the Fritsch graph, and test selection strategies on the Fritsch and icosahedral graphs. It also implemented the step-by-step view and export, a bitmask prototype that tests joint color occupancy among neighbors, the 2-SAT demonstration and Boolean-matrix closure approach proposed by ChatGPT, repeated random coloring, outer-face setup from an edge list, and the Traditional Chinese/English interface.
- **Gemini** helped Full-Field Contradiction Matrix
- **Gemini and ChatGPT** assisted with the experimental HTML/JavaScript visualization and solver development. Gemini drafted the original README.
