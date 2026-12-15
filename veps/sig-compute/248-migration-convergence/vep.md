# VEP 248: Live Migration Stability & Convergence Improvements 

## VEP Status Metadata

### Target releases

<!--
A PR must update this section during the planning phase of a given release in order to track it.
PRs that will not update the VEP during the planning phase will not be able to graduate the
VEP by creating a code PR to kubevirt/kubevirt to bump the phase in-code.

Please avoid targeting future releases in this section. Only capture the upcoming release.
For example, during the planning phase for version v1.123, do **not** target beta for v.124 in advance.
-->

- This VEP targets alpha for version: v1.9
- This VEP targets beta for version: v1.11
- This VEP targets GA for version: TBD

### Release Signoff Checklist

Items marked with (R) are required *prior to targeting to a milestone / release*.

- [X] (R) Enhancement issue created, which links to VEP dir in [kubevirt/enhancements] (not the initial VEP PR)
- [X] (R) Alpha target version is explicitly mentioned and approved
- [ ] (R) Beta target version is explicitly mentioned and approved
- [ ] (R) GA target version is explicitly mentioned and approved

## Overview

<!--
Provide a brief overview of the topic
-->

This proposal adds **iteration-aligned stall detection** using **remaining bytes** reported by QEMU. Once pre-copy stalls, the monitor uses the minimum **estimated downtime** in a trailing time window to choose when to start post-copy or adjust QEMU's downtime target for stop-and-copy. This aims to reduce both total migration time and the downtime (or time spent in post-copy) once pre-copy plateaus.

## Motivation

<!--
Why this enhancement is important
-->

When a VM's writable working set (WWS) is large compared to bandwidth, downtimes cannot be brought down low enough to trigger switchover automatically. Today, such cases are addressed by a static timeout derived from the VM size. However, this wastefully burns energy, compute, and bandwidth waiting for a conservative timeout:
    (a) **`completionTimeoutPerGiB`** defaults to **150s per GiB** (e.g. a 16 GiB VM can run **40+ minutes** before aborting). However, in most cases, a VM often stops making progress on the "remaining bytes" to transfer well before that.
    (b) existing stall detection using the legacy `progressTimeout` ("remaining bytes did not decrease") doesn't work as it fails to consider that remaining bytes **oscillate** up and down with workload phases or bandwidth fluctuations and consequently resets progress timers anytime "remaining bytes" decreases.

> __Workload Phase__
Many applications experience different "workload phases" throughout their lifecycle. For example, a database application might occasionally have a "flush phase" where it stops everything it is doing and flushes all data to disk. The key feature of a "phase" is that the underlying workload characteristics change, exhibiting different dirty rates, CPU usage, memory etc. Attempting to take advantage of short-term phase changes to lower downtime (or time spent in post-copy) is a key objective of this proposal.

> __Writable Working Set (WWS)__
WWS refers to the set of pages that are actively being written to. In the context of live migration, it is the portion of memory which the VM is writing to faster than can be transferred over.


## Goals

<!--
The desired outcome
-->

- Decrease total migration time, downtime, and/or the time spent in post-copy for VMs with high dirty rates.
- Trigger post-copy or pause-and-copy when pre-copy has meaningfully stalled, rather than only after long generic timeouts, so migrations do not spin indefinitely once they have converged as far as they can.
- Minimize permanent user-facing API surface. **`maxDowntimeMs`** is the only new top-level field in alpha. Stall-detector tunables live in **`MigrationPolicy.spec.experimental`** — a temporary, alpha-only block whose name and scope signal that its fields are not stable API and will be removed at GA (see **API Changes**). Operators on experimental clusters may tune stall-detector hyper-parameters there while we decide what to promote or bake into defaults.
- Ensure robustness against network fluctuations and failures.
    * Since migrations can last minutes, a temporary network drop should not trigger a switch-over as this is harmful especially in post-copy mode leading to data loss or significant performance degradation.

## Non Goals

<!--
Limitations on the scope of the design
-->

- Guarantee that `MaxCompletionTime` will never be exceeded. Only a best-effort attempt.
- Optimize bandwidth in multi-VM scenarios.

## Definition of Users

<!--
Who is this feature set intended for
-->

Cluster Admins: Admins managing multi-node clusters.
VM Admin: A VM owner/manager running their VM in a multi-node cluster.

## User Stories

<!--
List of user stories this design aims to solve
-->

- As a cluster admin, I want migrations to not waste bandwidth. For on-premise nodes, bandwidth consumption has been shown to be proportional to energy consumed during a migration (Performance and energy modeling for live migration of virtual machines, Liu et al.). For nodes hosted on the cloud, in many cases, bandwidth consumption is charged to me on a per-use basis. Either way, wasteful bandwidth usage costs me money.
- As a cluster admin, I want migrations to complete faster.
- As a VM Admin, I want to minimize the outage (downtime) for the applications running on my VMs.

## Repos

<!--
List of repositories this design impacts
-->
- kubevirt/kubevirt

## Design

<!--
This should be brief and concise. We want just enough to get the point across
-->

### Pre-requisite
This design discussion assumes the reader is familiar with the following concepts:
- Live migration
- Pre-copy, Post-copy, hybrid migration, and stop-and-copy
- Downtime
- Relationship between dirty rates, bandwidth, remaining data, and downtime
- Relevant parts of KubeVirt source code


### Stall Detection

Near "convergence", dirty rate, bandwidth, and remaining bytes vary by iteration: remaining data flattens and oscillates instead of trending down. We detect stall using remaining bytes and use a **local minimum** of QEMU's estimated downtime to guide switchover.

> __Convergence__:
Pre-copy **convergence** here means no net progress on remaining bytes iteration-to-iteration: remaining bytes fluctuate around the same level rather than continuing to fall monotonically.

At each sampled pre-copy iteration, the monitor records the remaining bytes, estimated downtime, and the job's `TimeElapsed`.

When `searchLocalMinima` enabled, we align the hypervisor to target a switch-over downtime of `windowMinDowntimeMs`—the lowest observed estimated downtime over recent history.

### Defining Stall

**Stall:** at the end of an iteration, remaining bytes for that iteration is greater than OR within an x% "stall margin" of the smallest remaining bytes among iterations whose job `TimeElapsed` is at least **`stallProgressTimeout`** seconds in the past. More concretely, at the end of any given iteration, we are stalled if the following holds:
* `currIterationRemainingBytes` $\geq$ `floor(minRecordOutsideWindowRemainingBytes × (1 - stallMargin/100))`
* Where `minRecordOutsideWindowRemainingBytes` = min({$\forall$ `record` $\mid$ `record.elapsedSeconds` $\leq$ `elapsedSeconds` - `stallProgressTimeout`})
* `stallMargin` is an integer percentage (default **4** meaning 4%), applied as `stallMargin/100`

![Stall](./stall.png)

> __Stall Progress Timeout (`stallProgressTimeout`)__:
New stall-detector knob (default **40s**) controlling the sliding window for stall detection and local-minimum selection (note: this is different from the legacy `progressTimeout` field).

Our proposed stall definition is reasonable and robust because it allows remaining bytes to rise temporarily—whether from a dirty-rate spike that pushes remaining bytes up or a temporary bandwidth drop—as long as the overall trend is still downward within the `stallProgressTimeout` window.

### Pre-copy Improvements with Dynamic Downtimes

After stall, the monitor can adjust QEMU's target downtime so pre-copy-only migrations can complete when the default **300ms** target is unreachable but a higher downtime is acceptable.

> __Target Downtime:__
The "target downtime" refers to the downtime configured in QEMU or another hypervisor. This is the threshold that when met, the hypervisor triggers its internal switch-over to stop-and-copy.

But instead of selecting any arbitrary target downtime, at the end of each pre-copy iteration, we set the target downtime to the lowest observed estimated downtime over a window of length `stallProgressTimeout` (with in the stall margin). More formally:

`targetDowntime = min([array of past downtime values in the last stallProgressTimeout duration]) × (1 - stallMargin/100)`

The key intuition here is that when a migration stalls, the downtime fluctuates up and down with the underlying bandwidth and dirty rates. So instead of pausing a VM and triggering stop-and-copy (or post copy) at any arbitrary duration, we purposely select the best moment to trigger a switchover based on historical data.

#### Max Downtime

Today, anytime a user wants to allow a migration that takes longer than **300ms**, they must configure `AllowWorkloadDisruption` to be true. However, for many workloads, downtimes greater than 300ms are completely acceptable and do not disrupt the workload. Today, users cannot express what it means for their workload to be "disrupted".

We identify this need and expose a new `maxDowntimeMs` field that caps the downtime target KubeVirt configures during pre-copy while keeping `AllowWorkloadDisruption` to false. This allows users to express a QoS constraint preventing migrations that would be a disruptive for a specific workload while allowing migrations with in the threshold to proceed.

> Note that since users can specify a `maxDowntimeMs` lower than QEMU's default of 300ms, virt-launcher must set QEMU target downtime once at migration start to `min(maxDowntimeMs, 300ms)` so a user-configured cap below **300 ms** is honored during pre-copy.

In the context of our dynamic downtime selection, when `AllowWorkloadDisruption` is false, the target downtime is calculated as follows:

```
recentDowntimes = [array of past downtime values in the last stallProgressTimeout duration]
recentDowntimes = append(recentDowntimes, maxDowntimeMs)
targetDowntime = min(recentDowntimes) × (1 - stallMargin/100)
```

### Adaptive Capabilities to Workload Phase Shifts

After a sustained increase in dirty rates or drops in bandwidth, the window minimum of `recentDowntimes` naturally rises as lower samples from the previous phase expire. A lower sample in a less write-intensive phase lowers the minimum as soon as it enters the window. Notice that this behavior provides this algorithm with robust capabilities for workload phase shifts.

This allows migrations to converge even when a previously observed low downtime can no longer be achieved due to the evolving state of the system.

### Switch-over Budget Check

Before taking a stall-triggered convergence action, QEMU's estimated downtime must be available and fit the remaining migration budget:

`estimatedDowntimeMs <= (floor(completionDeadlineSeconds × completionTimeoutFactor) - elapsedSeconds) × 1000`

The initial deadline is `completionTimeoutPerGiB × migrationSizeGiB`.

In simple terms: if the estimated downtime as implied by the current remaining bytes and bandwidth far exceeds the completion deadline as derived from `completionTimeoutPerGiB`, don't bother starting the migration.

This guards stop-and-copy from excessive pause and is most critical for **post-copy**, which cannot be cancelled mid-flight. Low bandwidth can raise `estimatedDowntime` and defer switch-over until it recovers.

The monitor applies this check both when deciding a stall-triggered action and when triggering a switchover due to the completion-timeout fallback. `completionTimeoutFactor` defaults to **2** which is consistent with KubeVirt's behavior today.

### Interactions with Auto Converge

**Auto-converge** (when enabled via existing migration policy) is a QEMU-side mechanism that throttles the guest so dirtying slows and pre-copy is more likely to reach QEMU’s target downtimes. In a typical migration, this feature should not conflict with the stall detection functionality.

Auto-converge checks only trigger after the first pre-copy pass. In a typical migration, every iteration (after the first) triggers a check. If the dirty rates over the time period is more than half as high as the total bytes transferred on the wire for two or more checks, QEMU throttles the guest by 20%. In consecutive iterations, if the dirty rates to bytes transferred ratio is still more than 1:2 for at least another two checks, guest is throttled by another 10%.

> __Note:__
The throttle thresholds, amounts and steps are all configurable in QEMU but KubeVirt does not touch the default. So this description is assuming these defaults.

If an iteration lasts longer than 5 seconds, an additional fallback timer triggers auto-converge checks anyway. Therefore, as long as `stallProgressTimeout` is greater than 10 seconds, the stall detection should not prematurely declare the migration stalled given that throttling the CPU is reducing the dirtying.

### Remaining Bytes vs Estimated Downtime as Decision Signals

Notice, during the "stall detection" phase, we use "remaining bytes" as our primary decision signal while "estimated downtime" is the primary decision signal during the phase we are trying to select an optimal switchover time.

This is an intentional design choice. "Remaining bytes" is the ideal signal to detect stall because it isn't influenced by transient bandwidth drops and is better at answering the question "is this migration making progress". On the other hand, once we are stalled, "estimated downtime" is the ideal signal because downtime is exactly the metric we are trying to minimize.

### Hyper-Parameters

During the design discussion, we have made mention of several hyper-parameters that go into this algorithm:

* `maxDowntimeMs`
* `stallProgressTimeout`
* `completionTimeoutFactor`
* `completionTimeoutPerGiB`
* `stallMargin`
* `searchLocalMinima`
* `progressTimeout` (legacy path only — unchanged semantics; see API Changes)

We present an argument for reasonable defaults that we can start with for these hyper-parameters in [migration-hyperparameters.md](./migration-hyperparameters.md), at least for the alpha phase of this proposal.

We hope to fine-tune these values throughout the alpha and beta phase by validating on experimental clusters to deduce optimal values for these hyper-parameters, or perhaps to even re-evaluate parts of this proposal entirely.

### API Changes

#### Permanent vs temporary API

This VEP adds **`maxDowntimeMs`** to `MigrationConfiguration` / `MigrationPolicy` as a **permanent** top-level field (shipping in alpha).

> __Note 1:__ CR validation rejects values larger than 2,000,000ms (the QEMU hard limit on downtimes) or less than or equal to 0.

During alpha/beta, stall detection uses **`experimental.stallDetector.stallProgressTimeout`**, not top-level `progressTimeout`. Legacy `progressTimeout` remains on the KubeVirt CR `migrationConfiguration` (default **150s**, "remaining bytes did not decrease") and is **not** on `MigrationPolicy` in alpha; it is expected to be added to MigrationPolicy later when fields are merged/repurposed toward GA.

At **GA**, **`stallProgressTimeout`** becomes permanent by **repurposing** top-level `progressTimeout`. Pre-existing custom `progressTimeout` values **will be overridden** on upgrade to the new default (**40s** under current design): legacy values are a poor fit for stall-detector semantics and are not preserved.

The remaining experimental knobs are expected to be dropped before GA and replaced with hard-coded constants.

#### Feature gate

`MigrationStallDetection` (Alpha) enables stall-detector behavior in virt-launcher. When disabled, migration convergence remains today's timeout-based monitor unchanged.

Per-field defaults, validation, and `spec.experimental` layout are documented in [migration-hyperparameters.md](./migration-hyperparameters.md).


### Exploring Real World Workloads

The mechanisms and definitions included in this VEP were inspired by real workloads. We looked at real data to see how different migrations behave when running varying workloads with different configurations. Included below are *some* of the workloads we looked at and their corresponding graphs. These graphs are intended to show the variations in behaviors like iteration times, remaining bytes, and dirty rates across different workloads.

![Example 1 Redis](./ex-1-redis.png)
![Example 2 MariaDB](./ex-2-mariadb.png) 
![Example 3 Redis](./ex-3-redis.png) 
![Example 4 Stressng](./ex-4-stressng.png) 
![Example 5 Kernel Compilation](./ex-5-kernel.png) 
![Example 6 Redis](./ex-6-redis.png)


### Limitations & Risks

In this section we acknowledge certain limitations of this approach and list scenarios where the current timeout approach wins:
1. Network drops can cause the stall detection algorithm to trigger (due to remaining bytes increasing). Switch-over can trigger once lower samples age out of the window, including while pre-copy is still making improvements after the network recovers. Perhaps future work can better address this edge case.
2. A benefit of the current timeout approach in KubeVirt today can allow migration to continue for a long time. In some cases, this can be good because you can get lucky and a phase changes in underlying application can allow VM to convergence at the target downtime. Nevertheless, if we increase the duration of the `stallProgressTimeout` window, we can still trade-off migration time in hopes of getting lucky and switching-over without help.
3. Since a large part of this design is to exploit fluctuations in dirty rates to trigger switchover at a local minimum, a significant risk factor with this design is that any delays in triggering the iteration boundary logic could trigger switchover too late to exploit that window. However, this is a quality risk. Not a correctness risk. The exact impact and severity of this risk is difficult to evaluate until after implementation.
4. Libvirt's remaining-bytes statistic used for stall detection excludes VFIO device state. In **alpha**, when stall detection is enabled on a VFIO VM, a warning is logged and post-copy switchover is skipped. Switchover decisions account for VFIO device state once QEMU 11.1+ is available in **beta**.
5. For massive VMs (e.g. order of 1000GB RAM) or VMs with VFIO devices, dirty bitmap sync at the end of pre-copy can take several hundred milliseconds to a few seconds, during which bandwidth can drop and inflate the estimate. See **Alternatives** §8 for a mitigation considered for large VMs.
6. QEMU's estimated downtime can fluctuate because it uses a short bandwidth sample.

## Implementation

Below is a condensed description of how the stall detector wires into virt-launcher's migration monitor. Feature-gating is described under **Feature gate** in **API Changes** above.


### Plumbing: Event-Based Iteration Loop

The migration monitor loop needs to react to iteration boundaries fired by QEMU. QEMU emits a `MIGRATION_PASS` QMP event each time it completes a dirty bitmap sync at the start of a new pre-copy iteration (i.e., the previous iteration's page transfer is complete and the dirty bitmap hahttps://www.drawbackchess.com/game/d49d2c7fb99ffb76272cce1541ac541d/blacks been re-scanned). Libvirt translates this into a migration-iteration domain event that virt-launcher subscribes to.


### How the monitor loop is structured

The migration monitor loop gains an **`iterationChan`** beside the existing error and polling channels. QEMU fires iteration events only between pre-copy passes; the **polling** arm still runs at its existing **400ms** cadence so a single long iteration (e.g. network stall) gets logging and timeout checks.

| Arm | Cadence | With stall detection enabled |
|-----|---------|------------------------------|
| **Poll loop** | every 400ms | Log and run completion-timeout checks using the last recorded estimate; refresh it from job stats when paused or in post-copy |
| **Iteration boundary** | each `MIGRATION_PASS` | Run the stall algorithm below |
| **Migration errors** | on failure | Unchanged |

When stall detection is disabled, the iteration channel falls through to today's timeout-based monitor logic; polling is unchanged. Thread safety is ensured using channels. All stall-detector state lives in and is managed by the monitor goroutine.

> __Note:__ Pseudocode below omits feature-gate checks and implementation optimizations. The monitor checks the completion timeout after processing any stall action.


### Core algorithm

The monitor runs the stall algorithm at **pre-copy iteration boundaries** after the first bulk copy (`MemIteration > 1`), using complete job stats with a nonzero downtime estimate and a non-regressing `TimeElapsed`:

1. **Tracks progress** — record the current iteration, expire samples whose elapsed time is at least **`stallProgressTimeout`** in the past, and fold those samples into `outsideWindowMin` (see **Design §Defining Stall**).
2. **Detects stall** — stalled when `remainingBytes ≥ floor(outsideWindowMin × (1 − stallMargin/100))`.
3. **Acts on stall** — evaluate the policy below near the current downtime minimum, or skip the near-minimum check when `searchLocalMinima = false`.

With `searchLocalMinima` enabled, feed estimated downtime samples into a monotonic deque from the first eligible iteration. The deque keeps samples in increasing order of estimated downtime, with the minimum at the front. Expire old samples from the front, remove samples from the back whose estimated downtime is greater than or equal to the current sample's, then append the current sample. The current sample stays in the window at least as long and provides an equal or lower minimum. A separate FIFO of remaining-bytes samples supplies `outsideWindowMin` for the stall check.

**Pseudocode** (iteration-boundary path only):

```
downtimeCandidates = empty deque

ON_ITERATION_BOUNDARY(elapsedMs, remainingBytes, estimatedDowntimeMs):
    outsideWindowMin = updateOutsideWindowMin(elapsedMs, remainingBytes)
    if searchLocalMinima:
        cutoff = elapsedMs - stallProgressTimeout * 1000
        while !downtimeCandidates.empty() && downtimeCandidates.front.elapsedMs <= cutoff:
            downtimeCandidates.popFront()
        while !downtimeCandidates.empty() && downtimeCandidates.back.estimatedDowntimeMs >= estimatedDowntimeMs:
            downtimeCandidates.popBack()
        downtimeCandidates.pushBack({elapsedMs, estimatedDowntimeMs})

    if !stallDetected:
        if outsideWindowMin != nil
           && remainingBytes >= floor(outsideWindowMin * (1 - stallMargin/100)):
            stallDetected = true
        else:
            return

    decideAction(estimatedDowntimeMs)            // see switchover policy below
```


### Switchover policy

`decideAction(estimatedDowntimeMs)` evaluates the following stall-triggered actions **in order**:

| Condition | Action |
|-----------|--------|
| `searchLocalMinima` enabled, current downtime not near historic local minimum | Wait; retry on a later iteration |
| estimated downtime is unavailable or exceeds the remaining migration budget | Wait; retry on a later iteration |
| Post-copy (`allowPostCopy`, `allowWorkloadDisruption`, non-VFIO) | Start Post Copy |
| `searchLocalMinima` disabled | Start Stop-and-coy |
| allowWorkloadDisruption=True | `MigrateSetMaxDowntime(min(maxDowntimeMs, nearMinimumThresholdMs))` |
| Otherwise | `MigrateSetMaxDowntime(nearMinimumThresholdMs)` |

See **Design §Pre-copy Improvements with Dynamic Downtimes** and **§Switch-over Budget Check** for rationale.


### Completion timeout

The monitor checks the completion timeout on the poll loop and at iteration boundaries. When wall-clock elapsed time exceeds the current completion deadline, an in-progress post-copy migration is left alone. For other migrations, the fallback requires `MemIteration > 1`, a nonzero downtime estimate, and the budget check from **Design §Switch-over Budget Check**:

| Condition | Action |
|-----------|--------|
| Fallback checks pass and effective `allowPostCopy` is true (non-VFIO) | `MigrateStartPostCopy` |
| Fallback checks pass, post-copy is unavailable, and `allowWorkloadDisruption` is true | `MigrateSetMaxDowntime(QEMU_MAX)`; on success, scale the current completion deadline by `completionTimeoutFactor` |
| Otherwise | `AbortJob` |

A previous target update does not prevent the fallback. If a fallback action fails, the deadline is unchanged and the monitor re-evaluates on its next check. If an extended deadline is reached, the same policy applies to the then-current deadline.

## API Examples

<!--
Tangible API examples used for discussion
-->

Cluster-wide default via KubeVirt CR:

```yaml
apiVersion: kubevirt.io/v1
kind: KubeVirt
metadata:
  name: kubevirt
spec:
  configuration:
    developerConfiguration:
      featureGates:
        - MigrationStallDetection
    migrationConfiguration:
      maxDowntimeMs: 900             # cap the stall-triggered downtime target at 900ms
```

Pre-copy-only migration with dynamic downtime — after stall, KubeVirt sets QEMU's target near the local minimum, capped at 5s. QEMU can continue pre-copy if it cannot meet that target:

```yaml
apiVersion: kubevirt.io/v1
kind: KubeVirt
spec:
  configuration:
    migrationConfiguration:
      maxDowntimeMs: 5000
      allowPostCopy: false
      allowWorkloadDisruption: false
```

Stall-triggered post-copy (alpha) — both flags are required; `maxDowntimeMs` does not influence this path:

```yaml
apiVersion: kubevirt.io/v1
kind: KubeVirt
spec:
  configuration:
    migrationConfiguration:
      allowPostCopy: true
      allowWorkloadDisruption: true
```

Workload disruption allowed — stall-triggered target updates still respect `maxDowntimeMs`. At the completion timeout, if post-copy is unavailable and the budget check passes, the monitor can set QEMU's maximum allowable target downtime:

```yaml
apiVersion: kubevirt.io/v1
kind: KubeVirt
spec:
  configuration:
    migrationConfiguration:
      allowWorkloadDisruption: true
```

Experimental-cluster tuning via `MigrationPolicy.spec.experimental` (temporary — removed at GA; not for production use):

```yaml
apiVersion: migrations.kubevirt.io/v1alpha1
kind: MigrationPolicy
metadata:
  name: stall-detection-test
spec:
  selectors:
    matchLabels:
      special: vmi-test-label
  experimental:
    stallDetector:
      stallProgressTimeout: 5
      stallMargin: 7
```


## Alternatives

<!--
Outline any alternative designs that have been considered
-->

1. **Iteration-count-based stall detection** (e.g. "no progress in N iterations") was considered but rejected. The primary concern is uncontrolled duration: since an iteration-count window has no sense of elapsed time, long iterations could consume a large fraction of the completion time budget for marginal benefit. Longer iterations already amortize dirty-rate fluctuations, so there is little variation to exploit, and when downtime is already in the tens of seconds the marginal benefit of shaving off a few seconds is low. A time-based window on job `TimeElapsed` (`stallProgressTimeout`) bounds stall detection regardless of iteration length.

2. **Dirty rate > bandwidth as a stall metric** was considered but rejected. Even when dirty rate exceeds bandwidth, remaining data can still decrease because page dirtying often involves the same working-set pages. The working set tends to be small, so migration can still make meaningful progress. Tracking **remaining bytes** captures this progress.

3. **Geometric-series completion-time model** ([alternate proposal](https://docs.google.com/document/d/15P45MB9LtXTBKMfFkC2CLvEj-Hf9B6lY-W4DIEAq_5w/edit?tab=t.0#heading=h.sj3tv6yulsis)) was considered. It modeled pre-copy as a geometric series to project completion time and defined "stall" as when projected completion time exceeded the budget or dirty rate > bandwidth. The current design was favored because it also optimizes **switch-over timing** and better handles dirty-rate and bandwidth variability. Moreover, this proposal also had the same concerns described in (2).

4. **Iteration-count-based sampling** (e.g. use the last 5 samples) was dropped for **`stallProgressTimeout`-derived time windows** (job `TimeElapsed`): a fixed iteration count ignores iteration length. Time-based sampling **self-adjusts:** short iterations yield many samples when **swings are large**, where a **fine-grained** local minimum matters most; long iterations yield fewer samples—acceptable because **(a)** they average-out phase-scale dirty-rate variation (often seconds per phase based on Automatically Characterizing Large Scale Program Behavior, Sherwood et al. 2002), smoothing the trace, and **(b)** when remaining data and estimated downtime are already large, small **relative** swings matter less than near convergence.

5. **Iteration-based downtime ramp-up** was proposed in https://github.com/kubevirt/enhancements/pull/249. The main idea of this proposal was to ramp-up the max allowable downtime by some amount after x iterations. See discussions on the PR for further details.

6. **Detecting stall from QEMU’s estimated downtime** was rejected: short-term bandwidth changes can move the estimate even when remaining bytes are flat.

7. **Proactive time budgeting** is not strictly an alternate *stall* design, but it was another considered enhancement in this VEP to improve convergence relative to `MaxCompletionTime`: act earlier when estimated downtime suggests the migration cannot finish inside the budget (e.g. `estimatedDowntime > maxCompletionTime - elapsedTime`). However, this approach is sensitive to temporary (or longer) drops in the network; meaning a drop in the network can inflate estimated downtime and fire the logic wrongly; this is especially dangerous for post-copy. Handling that robustly would add **significant complexity** for marginal benefit compared to the core stall work, so **proactive time budgeting is out of scope for now** and may be revisited in a follow-up if needed.

8. **KVM Dirty Ring** was considered as a way to mitigate long phases at iteration boundaries where guest-RAM transfer appears to stall while QEMU synchronizes dirty tracking with KVM. Dirty ring uses per-vCPU ring buffers so dirty pages can be harvested incrementally instead of a single long bitmap sync. This *could* shorten the time QEMU spends idle (i.e. not pushing bytes) and smoothen bandwidth fluctuations in some configurations involving massive VMs (i.e. 1000GB RAM). However, we were advised against this by QEMU engineers since dirty ring has historically been more experimental, and enabling it has other trade-offs such as a perpetual per-vCPU memory overhead and kernel version limitations. It also does not solve sync-delays caused by VFIO devices. Nevertheless, we intend to look further into enabling this feature for massive VMs only in beta.

9. **Maintaining independent downtime estimates** is a violation of "KubeVirt's Razer". Previously we considered maintaining our own smoothed/denoised bandwidth estimate and using that to derive an independent downtime estimate inside of KubeVirt. This was because QEMU's downtime estimates are noisy as they are based on a single sample of bandwidth data collected over the most recent 100ms. However, this added complexity to KubeVirt for a layer that belongs in the hypervisor (e.g. QEMU).

## Scalability

<!--
Overview of how the design scales
-->

The number of samples retained before and after stall is bounded by the `stallProgressTimeout` window.

### Justification
Let *k* be the number of iterations inside the `stallProgressTimeout` window. Per iteration boundary:
__Compute__:

- **O(1)** to read the window minimum from the front of the deque
- **O(1)** amortized to update the FIFO and deque, since each sample is inserted and removed at most once per queue

__Memory__:

- **O(k)** for the FIFO and deque combined

Notice that at an iteration cadence of 300 ms (QEMU's default downtime target is 300ms), the default 40-second window holds about 133 samples.


## Update/Rollback Compatibility

<!--
Does this impact update compatibility, and how?
-->

This VEP primarily introduces migration policy improvements. No compatibility issues are expected during alpha/beta updates.

At **GA**, when `MigrationStallDetection` graduates, the legacy timeout-based migration monitor (including "remaining bytes did not decrease") is removed. The top-level `progressTimeout` field is **repurposed** as `stallProgressTimeout` and **pre-existing custom `progressTimeout` values are overridden** to the new default (**40s** under current design). Legacy values are a poor fit for stall-detector semantics and are not preserved on upgrade.

This raises rollback compatibility concerns: downgrading after GA would leave `progressTimeout` at the new default with the old binary expecting legacy semantics. Nevertheless, we expect limited practical impact: legacy `progressTimeout` rarely mattered unless the network or QEMU made **no** progress for the full configured duration; the new default is much lower but still high enough that most clusters are unlikely to notice a behavior change even after a rollback.



## Functional Testing Approach

<!--
An overview of the approaches used to functionally test this design
-->

<!--
## Implementation History
Not Applicable

For example:
01-02-1921: Implemented mechanism for doing great stuff. PR: <LINK>.
03-04-1922: Added support for doing even greater stuff. PR: <LINK>.
-->

Functional testing must reliably trigger stall under controlled conditions: a sustained high dirty-rate workload plus capped migration bandwidth so pre-copy plateaus predictably. Outcomes are verified via migration phase/mode and virt-launcher logs.

Tests enable the `MigrationStallDetection` feature gate and use `stress-ng` in the guest. A `MigrationPolicy` sets `bandwidthPerMigration`, which the source migration proxy enforces on the direct migration stream, including multifd traffic. Each scenario sets policy fields such as `maxDowntimeMs` and `completionTimeoutPerGiB` as needed.

### Tests to update at feature-gate graduation

When `MigrationStallDetection` graduates and today's timeout-based monitor is replaced, existing migration E2E tests that assume legacy behavior must be revisited:

| Test area | Why |
|-----------|-----|
| Legacy progress abort | Expects abort via "remaining bytes did not decrease" with a short `progressTimeout` |
| Completion-timeout fallback | Completion-timeout switchover/abort semantics change with stall detector active |
| General migration monitor | Shared short `completionTimeoutPerGiB` setups may interact differently once stall detection is always on |

## Graduation Requirements

<!--
The requirements for graduating to each stage.
Example:
### Alpha
- [ ] Feature gate guards all code changes
- [ ] Initial implementation supporting only X and Y use-cases

### Beta
- [ ] Implementation supports all X use-cases

It is not necessary to have all the requirements for all stages in the initial VEP.
They can be added later as the feature progresses, and there is more clarity towards its future.

Refer to https://github.com/kubevirt/community/blob/main/design-proposals/feature-lifecycle.md#releases for more details
-->


### Alpha
* Initial implementation.
* Unit tests.
* `MigrationPolicy.spec.experimental` for temporary experimental-cluster tuning (removed at GA).
* Validate hyper-parameter choices on experimental clusters (no dedicated observability metrics).

Alpha implementation is split into three components spanning three PRs:
- Core Implementation
- Decoupling `MigrationConfiguration` in the KubeVirt CR from `MigrationPolicy` CRD
- Exposing Experimental API (`MigrationPolicy.spec.experimental`)

### Beta
* Stall-detector E2E tests (see **Functional Testing Approach**).
* Revisit hyper-parameter fine-tuning and how trade-offs should be exposed to users (since users should not be expected to manually configure knobs like "stallMargin").
* QEMU **11.1+** so estimated downtime used in switchover decisions accounts for VFIO device state.
* Investigate how feature works with high memory VMs (~1000GB) especially in the context of "Limitation" #5.

### GA
* Remove legacy code paths.
* Stall-detector knobs under `MigrationPolicy.spec.experimental` removed; most baked into defaults.
* Top-level `progressTimeout` repurposed as `stallProgressTimeout`; `progressTimeout` added to `MigrationPolicy`; pre-existing custom values overridden on upgrade not preserved.
* Legacy migration E2E tests updated (see **Tests to update at feature-gate graduation**).
* User documentation and changelog (especially documenting repurposed `progressTimeout`).
