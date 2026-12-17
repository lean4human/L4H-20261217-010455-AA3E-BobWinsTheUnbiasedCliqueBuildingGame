# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Bob’s winning strategy in Erdős’s one-edge clique-building game

## Original statement

    Does Bob have a winning strategy for every integer $n\geq 3$ in the following game? When all the edges have been coloured, let $G_R$ and $G_B$ be the graphs on all $n$ vertices whose edges are red and blue, respectively. Let $\omega(G)$ be the number of vertices in a largest clique of $G$. Alice wins exactly when $\omega(G_R)>\omega(G_B)$. Bob wins when his largest clique is at least as large as Alice’s, including a tie.

## Source or original work

    Paul Erdős, recorded by Richard K. Guy (1983) and indexed by Thomas F. Bloom as Erdős Problems 778, the one-edge-per-turn clique conjecture.

## Definitions and assumptions

    Start with all edges of the complete graph $K_n$ uncoloured. Alice moves first. The players alternate turns and each must choose exactly one previously uncoloured edge on each turn. Alice colours her edge red and Bob colours his edge blue. The game ends as soon as no uncoloured edge remains.
