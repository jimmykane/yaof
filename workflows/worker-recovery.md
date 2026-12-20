# Worker recovery

Distinguish a stopped worker from a legitimate wait.

## Prerequisites and inputs

Coordinator, reservation, current Run, Task, Dispatch, progress evidence, limits and a native reminder if enabled.

## Authorized steps

Handle completion and escalation mail immediately. Keep one next wake per active dispatch. On wake inspect worker-list, worker-show, bounded worker-read, dependencies, item and mail. Preserve known long operations. After the configured quiet period send one non-interrupting status request only to a confirmed live idle worker with authorized work remaining.

## When to stop

Ignore obsolete wakes. A hold, ambiguous liveness, human prompt or failed test cannot trigger a restart. Escalate once after the follow-up interval. Only the coordinator may retry a confirmed settled transient failure after the cause clears, within budget, using the same Task, preserved worktree and latest failed Dispatch as retry-of. Never kill or duplicate a worker for silence.

## Settled repair checkpoint and continuation

For any clean signed integration in this route, including an update performed by the coordinator, read back and verify the actual remote integration, signature, both parents, ancestry and latest live tips before claiming or dispatching the continuation. A successful request alone is insufficient.

A changed base, head or installation invalidates a publication decision. Before long checks and immediately before any write recheck the tips, grant, ownership and installation. If stale, stop publication and preserve owned work. Return a native checkpoint to the coordinator: original item, approved scope, Task and Dispatch, worktree and claim, exact old head and base, staged tree and approved paths, blob contents and modes or patch identity, remaining checks, completed checks and their inputs, and any uncertain write. Preserve the staged bytes until a successor verifies them. Never claim foreign edits or use another writer's worktree.

The profile must explicitly enable this route. The coordinator verifies settlement, resolves uncertain writes, checks the original grant, unused continuation allowance and cumulative repair ledger. If the feature needs a base integration, require its own existing maintenance grant and exclusive maintenance claim; use [branch maintenance](branch-maintenance.md) only after the writer settles, hold the maintenance claim and applicable target-ref coordination through authoritative integration settlement, then reconcile that settled claim. Where a profile serializes new routine claims through its designated Home, use that route without transferring existing accepted assignments or claims. Require a conflict-free eligible pair with no hold. Verify the resulting head includes both tips and the exact expected integration; no force or protected write. After verified integration or confirmation that no integration is needed, the sole allocator serializes the one continuation claim/reservation with current grants, tips, capacity and exclusive ownership, then rechecks before dispatch. An intervening writer or uncertain claim stops. A completed dispatch hands off one linked publication-only Task under the same approved item and attempt. A confirmed transient failed Dispatch may use the established same-Task retry instead where applicable; never use both. Record the continuation against the original accepted attempt before assigning. No second continuation when the base moves again or the new input changes scope.

On reassignment, establish the exact new owned worktree/head, preserve the original patch, and verify that the approved changes can be reapplied without conflict, changed intent, foreign edits or extra paths. Require exact expected bytes and modes and a complete reviewed diff against the new parent. Any conflicting or ambiguous change, unknown ownership, hold, missing grant, unverified integration or further drift stops. Leave the patch isolated, record and report the residual gate once privately to the coordinator with the next responsible party. A confirmed exhausted continuation or foreign ownership blocker is reported immediately; no need to wait for settlement or ownership resolution before the diagnostic. Request the owner decision once only when needed and do not intervene with the other writer. The single continuation does not consume another repair allowance or extend the push grant. Reuse earlier check evidence only where project rules permit and identical relevant source, configuration, dependencies, fixtures, runner and test inputs are established. Treat any unproven dependency as changed and repeat its checks. Run every mandatory current-parent commit and push gate, fresh required CI and independent review. An earlier green verdict cannot transfer.

## Approved administrative update

The operator can explicitly attest compatibility in the independent approval record for named assignments between exact old and new parent and shared revisions. Require an inspected change confined to administration with unchanged relevant project instructions, scope, grants, limits, safety gates, signing requirements, ownership, holds and approval. A document-only description, existing consent to a different revision or a filename is insufficient. Verify exact assignment and old/new pair, including the owner record and every admission check under the replacement installation. Reconcile uncertain effects, settle the prior dispatch and preserve the checkpoint. Then the coordinator may use a single continuation of the named assignment’s remaining original approved work, with current instructions, current tips and a new exclusive reservation if needed. Link it to the original item and accepted assignment. Use publication-only scope only if the checkpoint proves implementation is complete; preserve any remaining authorized implementation scope otherwise. For an accepted repair this shares the one repair continuation allowance. No continuation of a still-running writer, automatic compatibility inference, extra retry or broader approval. If any fact is missing or material change is present, preserve the work and stop for the appropriate decision.

## Verification

Check that the predecessor has settled, the grant and approval remain valid and the new receipt refers to the same Task for a retry, an explicitly linked publication-only Task for a settled repair continuation, or an explicitly linked administrative continuation for the named existing assignment’s remaining approved work. Verify the delegated original item, approval, exact old and new installation pairs when relevant, remaining scope and exclusive reservation. Re-arm supervision, maintain repair count and release on settlement.

Apply [authority](../policies/authority.md), [verification](../policies/verification.md) and [private coordination](../policies/communication.md) throughout.
