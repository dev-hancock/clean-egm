# Worked Example — Successive Refinement of a Complete Operation

This calibration uses pseudocode, not a prescribed template. Assume an existing import operation, an exclusive gate, a store and cleanup collaborators. No new service or boundary is required. `catch` handles the same failures in both versions; `finally` always attempts cleanup. Use the actual project's error and synchronization semantics in real code.

## Original

```text
import(job, cancellation):
    await gate.acquire(cancellation)
    try:
        if job.cancelled or job.deadline <= clock.now():
            return false

        rows = materialize:
            for each line in job.lines:
                if line is not blank:
                    yield ImportRow(job.id, trim(line))

        try:
            await store.insert(rows, cancellation)
            return true
        catch error:
            pending.remove(job.id)
            try:
                reservations.release(job.id)
            finally:
                completion.notifyFailure(job.id)
            raise ImportFailed(job.id, error)
    finally:
        gate.release()
```

The operation mixes three details with its main flow: deciding whether to skip, constructing rows and cleaning up a failed import. The gate, insert call and error boundary are important and must remain visible.

## First Candidate — Partial Refinement

Extract only `releaseFailedImport(job.id)`. The catch becomes easier to read, but eligibility and row construction still distract from the main flow. Do not judge the full opportunity using this partial candidate alone.

## Preferred Complete Candidate

```text
import(job, cancellation):
    await gate.acquire(cancellation)
    try:
        if shouldSkip(job):
            return false

        rows = createImportRows(job)

        try:
            await store.insert(rows, cancellation)
            return true
        catch error:
            releaseFailedImport(job.id)
            raise ImportFailed(job.id, error)
    finally:
        gate.release()

shouldSkip(job):
    return job.cancelled or job.deadline <= clock.now()

createImportRows(job):
    return materialize:
        for each line in job.lines:
            if line is not blank:
                yield ImportRow(job.id, trim(line))

releaseFailedImport(jobId):
    pending.remove(jobId)
    try:
        reservations.release(jobId)
    finally:
        completion.notifyFailure(jobId)
```

## Compare the Whole Operation

The main path now reads as acquire, skip if necessary, construct rows, insert and recover. A reader can understand WHAT happens without opening the helpers, and can inspect HOW a particular step works when changing it. The helpers have one caller; reuse is not required.

Check these guarantees before accepting a similar refactor:

- The job ID is stable and reading it has no effects. Otherwise preserve its original evaluation.
- The clock is read only when needed. Rows are fully constructed before entering the inner try; no lazy evaluation is introduced.
- The same cancellation signal reaches the same operations. The gate is held across the same work and is released only after successful acquisition.
- Removal precedes reservation release; notification is attempted even if release fails. If cleanup fails, its error still propagates rather than being replaced by a new wrapper.
- The insert error is wrapped only after successful cleanup. No new cancellation policy is introduced.

## Decision

Prefer the complete candidate because it clarifies both success and failure without a new component or dependency. This is a supported engineering preference, not automatic proof of a material defect or runtime equivalence.

Stop here. Wrapping the insert, gate acquisition or `return true` would only add navigation. Do not hide the gate or invent another architecture to shorten the method.

Use [readability](../references/readability.md) to judge the full original and candidate in real code.
