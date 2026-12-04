# CAIN-42 — scoped superorganism replication (E356R)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

Fresh-salt replication: a governed 2-of-3 colony is correct under Byzantine error where a matched single agent is not. Scope is narrow.

## What this repository is

Record-level evidence copied byte-for-byte from the CAIN-42 repository. Each bundle keeps
its own `MANIFEST.json`, `MERKLE_ROOT.txt` and standalone verifier. These bundles are
**not** OMEGA-sealed; they are published with that label so nobody mistakes them for a
sealed publication. A seal, when it exists, certifies re-verification at sealing time; it
is never proof that a claim about the world is true.

## Verify

```bash
python3 verify_all.py
```

It runs each bundle's own verifier. A failure is a finding, not a rounding error.

## Honest scope

Constructed microcosms except where a bundle says otherwise (the ARC-AGI-2 result is a
public benchmark). Same team wrote the engines and verifiers. **0 external attestations.**
No third-party audit.

AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED
