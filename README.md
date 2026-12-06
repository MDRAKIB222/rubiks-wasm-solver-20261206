# Rubik's Cube WASM Solver

Two-phase Kociemba-style search written from scratch in C, compiled to WebAssembly and embedded as base64 in `main.ts`. Coordinates: corner twist, edge flip and UD-slice (phase 1); corner, UD-edge and slice permutation (phase 2). All move and pruning tables are generated at startup from a 3D sticker model. The search runs in three axis frames and their inverses under a fixed deterministic node budget per cube (no clock reads), so repeated runs write identical bytes.
