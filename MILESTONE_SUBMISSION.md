# Milestone v1 submission

## Title

AgentEscrow v1: staged agreements and finalized proof gates

## Changes & Improvements

Pinned this milestone's implementation and deployment evidence to commit 2af21e514d02a683a02bdcf9fb42ee311249ad9a. Added staged agreements with 1–8 immutable stage budgets, provider acceptance, claim-revision binding and deadline recovery. Stage release requires finalized GenLayer SUCCESS, every mandatory criterion PASS, all sources OK and HIGH confidence. Task commitments prevent cross-agreement replay. Completed stages earn withdrawal credits, while expiry refunds unearned funds. Evidence uses full-body SHA-256 and rejects oversized or invalid UTF-8 sources. The suite reports 80 passing local tests. Both contracts and policy creation finalized on Studio Next (61997). The live settlement demo stopped at funding because of a hosted RPC database error. Studio balances are simulated. The exact comparison is pinned in the evidence. The baseline's rewarded review SHA still needs steward confirmation.

## Evidence

- [Exact repository comparison, pending rewarded-base confirmation](https://github.com/ehsandto/proof-of-outcome/compare/c65c0a5819b0d7a6ce0830595be0be4d5c4c35f3...2af21e514d02a683a02bdcf9fb42ee311249ad9a)
- [Implementation's original milestone documentation](https://github.com/ehsandto/proof-of-outcome/blob/2af21e514d02a683a02bdcf9fb42ee311249ad9a/MILESTONE_V1.md)
- [Deployment receipts, addresses and source hashes](https://github.com/ehsandto/proof-of-outcome/blob/2af21e514d02a683a02bdcf9fb42ee311249ad9a/deployments/escrow-studio-next.json)
- [Local test results and scope](https://github.com/ehsandto/proof-of-outcome/blob/2af21e514d02a683a02bdcf9fb42ee311249ad9a/evidence/milestone-v1/local-validation.json)
- [New escrow contract](https://explorer-studio-dev.genlayer.com/address/0xed0D38AC2472d3D732D0D1c220F0B7f12b9Eb1fd)

Change type: new contract functionality / security improvement, using the
closest available form option. This file is draft copy; no portal form was submitted.

## Response to the comparison request

Thank you, Joaquin. I pinned the implementation and deployment evidence to 2af21e514d02a683a02bdcf9fb42ee311249ad9a and supplied the full-SHA comparison from c65c0a5819b0d7a6ce0830595be0be4d5c4c35f3. GitHub confirms three commits and 20 changed files, with that base as the merge base. All three earlier commits contain the same registry source matching the historical deployment hash, and none contains staged escrow. The comparison documents the new consumer, budgets, finalized-certificate gates, credits, deadlines and evidence hashing. The rewarded Project's reviewed SHA is absent from the public evidence, so its identity still requires confirmation. Please confirm your archived reviewed SHA or share it if different, so the comparison can use the exact rewarded base. Earlier proof matrices are excluded from the novelty claim. The pinned deployment manifest states that live settlement stopped at funding because of the hosted RPC error.
