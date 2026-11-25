# Displaying Condorcet cycles

**Recommendation (Codex)** — Keep the triangular pairwise table and its
existing Copeland order. Within each matchup cell, show the head-to-head
winner above the loser. Mark the cells whose wins participate in a cycle
with an inset border and a visible **Cycle** label.

## What readers should see

- The row and column headers retain the same candidate order. Explain near
  the table that the higher score appears first within each matchup.
- Each cell retains both vote counts, their percentages, and the
  no-preference count where available. For equal scores, keep the existing
  candidate order within the cell and label it **Head-to-head tie**.
- Place the cycle border around each participating cell. The cells may be
  separated in the triangular table. Repeat the label in each marked cell
  so readers can identify it without relying on color or proximity.
- When any cells are marked, add a short legend. Suggested text is
  “Cycle marks a head-to-head win that is part of a loop of wins.”
  Reserve **Copeland tie** for candidates sharing a Copeland standing.
  A cycle among some candidates can coexist with a Condorcet winner.

## Minneapolis Ward 2, 2021

On the
[pairwise results page](/id/2021-11-02_Minneapolis-2021-Ward-2-Cast-Vote-Record#pairwise),
the following three cells would have the cycle border. The first candidate
in each row of this example would appear on top in that cell.

| First line | Second line |
| --- | --- |
| Robin Wonsley Worlobah, 4,056 | Yusra Arab, 4,037 |
| Yusra Arab, 4,324 | Cam Gordon, 4,099 |
| Cam Gordon, 3,708 | Robin Wonsley Worlobah, 3,635 |

All three candidates have a 4–1–0 record. The Copeland summary can describe
their shared standing, while the marked cells show how their wins form a loop.

## Implementation

1. Use the pairwise matrix that feeds the table to build a directed graph.
   Each strict head-to-head win supplies an edge from winner to loser.
   Equal scores supply no edge. A win participates in a cycle if its loser
   can reach its winner by following directed edges. One way to compute
   this for the entire table is to find strongly connected components and
   mark each strict win whose endpoints are in the same component. This
   also handles cycles longer than three candidates and overlapping cycles.
2. Attach cycle membership to the matchup data that AWT passes from
   `ResultConduit.update_pairwise_result()` to
   `jinja_pairwise_snippet()`. Derive it from the same matrix used for the
   displayed counts, including when ballot transformation is enabled.
3. In `templates/pairwise-snippet.html`, use the scores to order the two
   candidate lines within each cell, keeping names, colors, and percentages
   attached to the corresponding candidate. Use the same order in the
   fallback rendering path. Add the cycle label and a CSS class for the
   inset border. Retire the position-based dagger and footnote where the
   winner-first display replaces their explanation.
4. Verify Minneapolis Ward 2, a cycle of four or more candidates, a cycle
   below a Condorcet winner, an equal-score matchup, and an acyclic contest.
   Check that the table keeps its existing Copeland order and that only
   strict wins belonging to a cycle receive the border.
