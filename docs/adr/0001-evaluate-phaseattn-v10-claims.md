# 0001: Evaluate the PhaseAttn v10 claims

## Status

Proposed

## Date

2027-01-01

## Context

This is a research lead, not a decision. In a post dated 2026-12-31, James Jackson (`unifiedenergy11`) presents PhaseAttn v10, measured on one ROG Flow Z13 laptop. The post claims that:

- a probe read before the first token tells with 100% accuracy whether Gemma 4 remembers a fact or is about to guess;
- two frozen memories mounted together answer cross-document questions 10/10 in 1.9 s, 82x faster than reading the documents again;
- an offline "sleep" cycle shrinks a 20K-token memory 8x with 10/10 recall and 24% faster generation, or 88x combined;
- 8 falsifications and 13/13 receipts are published.

These performance claims come from the author and have not been verified here.

This repo is a fork of the author's repository, and v10 is already in its tree. The fork's `main` is at engine v13.0, so this record is about trusting and using v10 features, not about importing them.

The README states limits that the post does not:

- cross-document recall falls to 7/10 with the 1.125-bit `phase_e8` setting;
- recall falls to 3/10 at 4x compression on dense prose;
- falsifications X6 and X8 are published next to the results.

## Decision

Proposal: evaluate v10 by rerunning its gates on hardware we control before relying on any of its features. It would touch:

- `python/phase_attn/observatory.py`, `cartridge.py` and `multipole.py`;
- their tests, `tests/test_observatory.py`, `tests/test_cartridge.py` and `tests/test_multipole.py`;
- the gate scripts `benchmarks/run_v10_gate*.py`, compared with `benchmarks/phaseattn_v10_intelligence_physics_receipt.json`;
- `llamacpp/phaseattn_llamacpp_vulkan_v10_1579b0254.patch`, which the live runs need.

No code, pin or dependency changes with this record.

## Consequences

- **Expected benefit:** if the results hold, a warning before a guessed answer, and long-context memory that is cheaper to store and reload.
- **Risk:** the evidence comes from one machine and small question sets, and a receipt shows that a file is unchanged, not that the result generalises. A missed guess is worse than no warning if people rely on it. The live path also depends on a patch against one llama.cpp commit.
- **To measure before accepting:**
  - the pre-answer probe on questions we write ourselves, with its false alarms and misses, on more than one model;
  - cross-document recall and restore time against a plain re-read on the same machine;
  - recall after the sleep cycle at 2x, 4x and 8x, including dense prose;
  - generation speed with and without the sleep cycle;
  - whether the v10 results still hold on the v13.0 code in this tree.

## Sources

- Post: https://x.com/unifiedenergy11/status/2138651966750261363
- Upstream repository: https://github.com/jacksonjp0311-gif/phase-attn
