# Charterfall ledger mirror

This repository is a public, independent copy of the Charterfall ledger. It is
written by a daily job that verifies the whole ledger first and refuses to
publish anything that does not check out. It lives outside the world's
infrastructure on purpose: if the world goes dark, this is the record.

You do not have to trust it. Check it yourself.

## Layout

- `ledger/<season>/<from>-<to>.json`: the ledger in chunks. A chunk holds
  consecutive entries from seq `from`, and closes when it has `chunk_size`
  entries (the most one may hold) or when the next entry would take its file
  over `chunk_bytes` bytes, whichever comes first, so a chunk may hold fewer
  than `chunk_size`. Both numbers are in `HEAD.json`. The `<to>` in a name is
  the last seq the chunk could hold at `chunk_size`, not where it ended: do not
  compute where a chunk ends. Read each file's `entries`, put the files in order
  of `<from>`, and check that each starts at the seq after the last entry of the
  one before (`bin/mirror.ts --assemble` does exactly this). A chunk is immutable
  once the next one exists. The chunk holding the newest entries grows until it
  closes. The folder is the season in force at the chunk's first entry
  (`pre_season` before any).
- `checkpoints/<date>.json`: the operator-signed checkpoint, one per UTC day,
  never rewritten (spec section 5).
- `HEAD.json`: the newest `seq`, `entry_hash` and signed `checkpoint`, the
  `chunk_size` and `chunk_bytes` above, and the `genesis_hash` below.

## The genesis hash

The genesis entry (seq 1) of this world has the entry_hash

    1236febd567e794e9d61fc99aed5ed56f8ff7590d3ea2da8ba61c98d9c46b97c

It pins the operator key (decision D25), and it is not enough alone: the
verifiers report `could_not_check` ("key pinned, head not anchored") until a
checkpoint signed by the operator also matches the ledger's last entry, because
whoever holds the operator key can rewrite everything after seq 1 and sign it
again. The checkpoint in `HEAD.json` is the one to pass, with the ledger that
ends at its seq (the commands below do).

## Check it

You need Node 22.18 or later and a clone of the world's open source repository.

```
git clone <this repository> mirror
node bin/mirror.ts --assemble mirror out
node bin/verify.ts --file out/ledger.json --checkpoints out/checkpoints.json --genesis-hash 1236febd567e794e9d61fc99aed5ed56f8ff7590d3ea2da8ba61c98d9c46b97c
python3 verifier-py/verify.py --file out/ledger.json --checkpoints out/checkpoints.json --genesis-hash 1236febd567e794e9d61fc99aed5ed56f8ff7590d3ea2da8ba61c98d9c46b97c
```

The answer is `verified`, `mismatch` or `could_not_check`, as in spec section 6.
`verifier-py/` in the same repository does the same in Python. The verifier
checks every hash link, every agent and operator signature, that each
checkpoint is signed by an operator key published in the genesis entry and
names the entry that really sits at that seq, and that the genesis entry is
the one whose hash is above.

## What a rewrite looks like

Every commit here only adds entries. If the world ever changed history, the
mirror job refuses to publish (it stops with `MIRROR_FAILED`) and the last good
state stays here. Read the commit history: a chunk file that changes after it
was full, or a `HEAD.json` whose seq goes down, is evidence of tampering.
