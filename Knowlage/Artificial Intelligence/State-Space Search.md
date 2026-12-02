---
tags:
  - ai
  - search
---

# State-Space Search

A search problem specifies an initial state, applicable actions, a successor model, a goal test, and action costs. A state should retain the information needed for those decisions. A state-space graph represents possible transitions. A search tree records paths explored from a particular start, so the same state can appear more than once. A frontier holds paths waiting to be expanded, and predecessor links recover the chosen action sequence.

**Examples from Lecture 3.** A road map represents cities as nodes and road lengths as edge costs. The two-room vacuum needs the robot's room and both rooms' dirt flags, giving $2\cdot2\cdot2=8$ states. Its goal test checks whether both rooms are clean. The chosen cost can represent actions, distance, or energy.

## Which node is expanded next?

| Method | Frontier rule | Completeness and optimality |
| --- | --- | --- |
| Breadth-first search | FIFO queue, shallowest first | Complete with finite branching. Minimizes steps and is cost-optimal for equal positive step costs. |
| Depth-first search | Stack or recursion, deepest first | Complete on a finite graph with a visited set. Can get lost in unbounded tree search and has no shortest-path guarantee. |
| Depth-limited search | DFS with a depth cutoff | Finds reachable goals within the cutoff with finite branching. |
| Iterative deepening | Repeat depth-limited search with increasing limits | Combines BFS's shallow-goal guarantee with depth-first memory under finite branching and equal step costs. |
| Uniform-cost search | Smallest cost so far $g(n)$ | Cost-optimal with nonnegative costs. A positive lower bound on step costs and finite branching ensure completeness in the usual unbounded search setting. |
| Greedy best-first | Smallest heuristic $h(n)$ | Can prioritize a cheap-looking route whose actual cost is large. |
| A* | Smallest $f(n)=g(n)+h(n)$ | With admissible $h$, A* tree search or graph search that reopens improved states is optimal under standard termination conditions. Consistency allows graph search to close expanded states permanently. |

With branching factor $b$ and shallowest goal depth $d$, breadth-first tree search can store a frontier exponential in $d$. Depth-first can retain a single path and its pending siblings. When backward successors and a goal state are available, bidirectional search can cut the uniform branching estimate from order $b^d$ to $b^{d/2}$ per side.

## A* example from slides 25–27

Take A as start and J as goal. Labels on the nodes give $h$. Edge labels give travel costs. The graph below reconstructs the slide's example with the goal heuristic set to zero.

```mermaid
flowchart LR
  A["A (h=10)"] ---|6| B["B (h=8)"]
  A ---|3| F["F (h=6)"]
  B ---|3| C["C (h=5)"]
  B ---|2| D["D (h=7)"]
  C ---|1| D
  C ---|5| E["E (h=3)"]
  D ---|8| E
  F ---|1| G["G (h=5)"]
  F ---|7| H["H (h=3)"]
  G ---|3| I["I (h=1)"]
  H ---|2| I
  E ---|5| I
  E ---|5| J["J (h=0)"]
  I ---|3| J
```

The lowest-priority nodes expand as follows.

| Node pulled | $g$ | $h$ | $f$ | New or improved candidates |
| --- | ---: | ---: | ---: | --- |
| A | 0 | 10 | 10 | F at 9, B at 14 |
| F | 3 | 6 | 9 | G at 9, H at 13 |
| G | 4 | 5 | 9 | I at 8 |
| I | 7 | 1 | 8 | J at 10, H improved to 12, E at 15 |
| J | 10 | 0 | 10 | Goal reached |

The route A → F → G → I → J costs $3+1+3+3=10$. An admissible heuristic satisfies $h(n)\le h^*(n)$, where $h^*$ is the true remaining cost. A consistent one also satisfies $h(n)\le c(n,n')+h(n')$ on every edge. Here G → I demonstrates inconsistency, since $5>3+1$. The numerical trace uses the given labels and reaches the goal without needing to reopen a closed state.

Heuristics can come from relaxed problems, subproblems, or learned estimates. Straight-line distance is a lower bound for road distance when both use compatible units and travel distance is the objective. Learned estimates need a separate bound if the optimality guarantee matters.

The graph state is a task-specific abstraction. [[State-space equations]] describe how physical variables evolve, and [[Robot Motion Planning]] uses those dynamics to define feasible transitions. For uncertain states and longer-term action effects, see [[Bayes Filter]] and [[Sequential Decisions and MDPs]].

Source — [[AI Course Sources#Lectures|Lectures 3 and 3-2]], slides 4–32. [[Artificial Intelligence|AI course home]]
