# Milestone v2 — Bilateral escrow closeouts

V1 uses finalized ProofOfOutcome certificates to earn stage credits. If a job
ends early by mutual agreement, v2 lets the parties close it before their
settlement window expires and split only the funds still locked. This covers
cases such as a client retiring a task after accepting and paying for an earlier
stage.

## Review baseline

The prior submission pinned its v1 implementation to
[`2af21e514d02a683a02bdcf9fb42ee311249ad9a`](https://github.com/ehsandto/proof-of-outcome/tree/2af21e514d02a683a02bdcf9fb42ee311249ad9a).
The branch point for v2 is
[`b4eac832a41e818025d9a1f877bd1058fe97182d`](https://github.com/ehsandto/proof-of-outcome/tree/b4eac832a41e818025d9a1f877bd1058fe97182d),
which adds v1 review documentation. The v2 code delta begins after that commit.
The Portal's exact rewarded review SHA still requires steward confirmation. Use
the pinned v1 implementation commit when verifying the historical deployment
manifest against local source files.

## Review the workflow

1. Fund and accept a staged agreement. To reproduce the partial-delivery case,
   verify a matching registry claim and release the first stage. In the test
   fixture, this leaves 20 locked and credits 10 to the provider.
2. Either wallet reads `get_agreement(id)` and sends
   `propose_closeout(id, next_stage, closeout_nonce, provider_amount, expires_at)`.
   Use integer base units for the amount and Unix seconds for expiry. The
   provider amount is a portion of the remaining balance. The client receives
   the rest. The return value is the new offer nonce.
3. The other wallet checks `get_closeout(id, nonce)` for the exact split,
   proposer, stage, balance and expiry. It can accept that nonce or post a
   counteroffer using the current nonce. The proposer can withdraw its open
   offer. Posting or withdrawing an offer leaves the escrow balance locked.
4. Acceptance records the timestamp, closes remaining stages and credits both
   wallets. The prior earned stage retains its certificate fingerprint. With
   a provider split of 7, the fixture ends with 17 provider credits, 13 client
   credits and zero locked. Historical offers remain readable by nonce.

A proposal expires at its stated time, which must be within the current stage's
settlement window. Any stage release changes the snapshot and invalidates the
old offer. An offer can never block an independently eligible release or expiry
refund. A replay after acceptance cannot credit either wallet twice.

Closed stages are recorded as `CLOSED_BY_AGREEMENT`, distinct from `EARNED`.
The closeout receipt records bilateral consent. The proof path still requires
the finalized registry certificate. Both paths credit the existing withdrawal
ledger. An external payout request is a separate transaction from the credit.

## Reproduce

Use Python 3.12 and Node 24. From the repository root:

```sh
python -m pip install -r requirements.txt
npm ci
genvm-lint check contracts/proof_of_outcome.py --json
genvm-lint check contracts/agent_escrow.py --json
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 python -m pytest -p gltest.direct.pytest_plugin -p no:cacheprovider tests/direct -q
python tools/static_checks.py
npm run typecheck
```

All **97 tests** passed locally, including **17 new closeout cases**. Both
contracts passed GenVM lint. Static checks and TypeScript type checking passed.
The direct suite executes both contract sources in GLSim. It uses mock evidence
and model responses and captures withdrawal message emission. Coverage includes
partial delivery, both proposer roles, both split endpoints, scope, consent,
nonce replacement, expiry races and conservation of funds. V2 validation scope
is local simulation. A Studio deployment of this source requires a fresh
escrow instance.
