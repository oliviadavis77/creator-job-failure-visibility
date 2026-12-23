# Node.js Backend API Feature Flags With 3 Keys for Nightly Rollout Reconstruction

Keep a nightly pipeline's feature flag decision attached to the job that executes it. If an incident responder cannot join a log entry to its run, targeting subject, and configuration revision, stop expanding the rollout. Those 3 keys make a percentage decision explainable after the configuration changes.

Short answer: evaluate feature flags in the backend, use a stable authenticated subject for percentage rollout and user targeting, and record the decision before scheduling work. Let the browser display that decision. For a B2B SaaS nightly data pipeline, incident reconstruction also requires the worker to carry the accepted decision through retries. A search for today's flag value cannot explain yesterday's execution.

## How should a backend API record feature flags for a percentage rollout?

Start with the question an on-call engineer needs to answer: why did this tenant's import use the new transformation? The API might have evaluated one configuration while a worker later evaluated another. Searching for the flag name alone would leave both decisions in the result set, without identifying which one governed the output. This is a failure mode to design against, not evidence of a particular production incident.

Follow the job.

For this design, make run_id the logical nightly run, subject_id the authenticated targeting subject, and config_revision the immutable revision used for evaluation. In a tenant-wide import, choose the tenant as that subject; a rollout keyed to an individual browser user would let two users request different behavior for the same tenant's data. If the feature truly belongs to a user, use the authenticated user ID instead. Decide the scope before implementing the hash. Fowler's discussion of feature toggles separates the decision from the toggle point and describes cohort-based canary releases; the operational extension here is to preserve that decision with the scheduled work.

A retry gets a new attempt_id but keeps its run_id and accepted flag decision. A deliberate replay under a different configuration gets a new execution record linked to the original run. Otherwise, a search may make a retry look like a fresh rollout decision.

## Keep percentage assignment separate from execution

Define an explicit order: a global disable wins, an explicit subject override comes next, and the percentage rule applies to everyone else. The order is part of this proposed policy. Record the winning reason, because an enabled result alone cannot distinguish a targeted subject from a percentage cohort.

Use a stable hash input containing the flag key and the chosen subject. Keep configuration revisions out of that input. Including the revision would reshuffle subjects whenever the configuration changed, which would make a threshold increase difficult to interpret. Keep the hash algorithm and input encoding consistent across evaluators, or centralize evaluation behind the backend. A bucket is assignment evidence; it is not a measured adoption rate.

Here is a Go reference evaluator for the policy. The Node.js API should implement the same contract or call an evaluator that owns it. The example deliberately accepts an already authenticated subject and an already loaded configuration snapshot. It does not implement authentication, persistence, or a queue.

```go
package flags

import (
    "crypto/sha256"
    "encoding/binary"
    "fmt"
)

type Config struct {
    Revision string
    Enabled  bool
    Percent  int
    Targets  map[string]bool
}

type Decision struct {
    Enabled  bool
    Reason   string
    Revision string
    Bucket   int
}

func Evaluate(flag, subject string, c Config) (Decision, error) {
    d := Decision{Revision: c.Revision, Bucket: -1}
    if flag == "" || subject == "" || c.Revision == "" {
        return d, fmt.Errorf("missing evaluation identity")
    }
    if c.Percent < 0 || c.Percent > 100 {
        return d, fmt.Errorf("percentage outside 0..100")
    }
    if !c.Enabled {
        d.Reason = "global_disable"
        return d, nil
    }
    if enabled, found := c.Targets[subject]; found {
        d.Enabled, d.Reason = enabled, "subject_override"
        return d, nil
    }
    input := fmt.Sprintf("%d:%s%d:%s", len(flag), flag, len(subject), subject)
    sum := sha256.Sum256([]byte(input))
    d.Bucket = int(binary.BigEndian.Uint64(sum[:8]) % 10000)
    d.Enabled = d.Bucket < c.Percent*100
    d.Reason = "percentage"
    return d, nil
}
```

The 10,000 buckets provide a fixed assignment space. At a configured 25 percent, this rule accepts buckets below 2,500; it does not promise that exactly one quarter of a small tenant population will be enabled.

Small cohorts won't divide neatly.

The example uses integer percentages. Document that boundary instead of allowing the API to accept precision the evaluator cannot represent. Another limitation is that percentage targeting counts subjects, not pipeline volume: one tenant may contribute much more work than another. This design is not suitable for enforcing a strict processing-capacity ceiling. Use admission control for that requirement, and keep the flag responsible for selecting behavior. The trade-off is an additional control to operate, with a separate reason to record when work is deferred.

At the API boundary, obtain the subject from the authenticated context. Do not trust a subject ID or enabled boolean supplied by a React client. Return the effective decision for display, and reevaluate or retrieve the authoritative decision when accepting work. If a request only previews a decision, label it as a preview in the event stream so it cannot be mistaken for execution evidence.

For the nightly scheduler, persist the selected decision with the job intent before dispatch. Treat configuration as immutable for that execution. Read the configuration snapshot once, then evaluate against that snapshot; separately reading a revision and its targeting rules risks recording a combination that never existed.

## Search the evidence before changing the rollout

Use structured events for decision acceptance, dispatch, attempt start, and completion. Each event should carry the 3 reconstruction keys. Add event_name, flag_key, enabled, reason, attempt_id where applicable, and an event timestamp. Include the bucket only when percentage targeting ran. An unset bucket must not appear to be bucket zero.

For example, reserve run_id nightly-tenant-42, subject_id tenant-42, and config_revision cfg-17 for a synthetic verification run. These are test identifiers, not production observations. Search by run_id first, narrow to the tenant, and inspect which revision the accepted decision names. Then follow attempts and output records. Compare that revision with the retained configuration snapshot when investigating why the subject qualified. If the snapshot is gone, a revision string alone cannot reconstruct the targeting rules.

Preserve the evidence.

Don't log customer payloads.

Store accepted decisions durably with job state; treat searchable logs as the investigation view. This adds storage and retention work, but it avoids making execution correctness depend on whether a log collector delivered an event. Retain configuration snapshots for the same investigation window as their job records. Use opaque subject identifiers and keep customer payloads out of targeting events. Restrict access to the mapping back to customer identities.

Duplicate delivery needs its own evidence. Give the output write an idempotency key based on the logical operation and destination, and make the destination enforce uniqueness or an equivalent atomic check. Attempt IDs belong in logs, not in that key: a new attempt must not authorize a second copy of the same output. Merely logging an idempotency key does not enforce anything.

## Verify the contract and roll back deliberately

Before expanding exposure, test repeated evaluation of the same flag and subject, explicit true and false overrides, global disable precedence, and the 0 and 100 percent boundaries. Reject missing identity and invalid percentages. Check shared fixture decisions across the API and worker implementations, including non-ASCII subjects if they are allowed; the encoding above uses byte lengths. A language port must preserve those bytes.

Then exercise the execution path. Hold a queued job, publish a changed configuration, and release the job. Its worker should report the originally accepted revision. Retry it and verify that the output appears once while the attempt history remains visible. Interrupt dispatch after persisting intent and verify that reconciliation can find and dispatch the pending work. These checks test the evidence chain and delivery behavior that a pure evaluator test cannot cover.

Rollback has two scopes. Disable new decisions to stop fresh enrollment. Separately decide whether already accepted jobs should finish, pause, or be canceled through an execution control. Pinning decisions makes historical execution explainable, but it also means a new disable does not automatically change queued work. Record cancellation and replacement as explicit events. If an urgent execution stop is required, check that control before side effects and document what happens to partially written output.

After a rollback, search the accepted decisions, attempts, and destination records together. Confirm which runs used the prior revision and which were stopped before writing. Keep that evidence available through the next investigation window. Resume expansion only when a responder can explain one run end to end without guessing which configuration the worker saw.

## References

- Martin Fowler, Feature Toggles: https://martinfowler.com/articles/feature-toggles.html
