# Paradox Builder

Objective

Build a sequence of 12 statements such that the final system is consistent.

Each statement defines its own truth value based on Boolean operations and references to other statements.

Win if the system is satisfiable (all statements can simultaneously be TRUE or FALSE).

Lose if the system is inconsistent or undecidable within engine limits.

Game Components

Statements S1, S2, …, S12

Operations: TRUE, FALSE, NOT, AND, OR, XOR, NAND, NOR, IMPLIES

Dependency graph: nodes = statements, edges = references

Allowed Operations

Each round, 4 random operations are selected from the full set.

Player may only use operations allowed for the current round.

Each operation has a limited allotment (random per game), e.g., you can only use NOT 3 times, AND 2 times, etc.

Remaining allotments must be tracked by the player.

Statement Rules

Only 3 direct TRUE or FALSE statements allowed per game.

Statements may reference other statements that are not yet defined.

Statements must be syntactically valid using only allowed operations for the turn.

Statements can reference multiple other statements as permitted by the operation.

The game is single-player, deterministic, and timing-independent.
