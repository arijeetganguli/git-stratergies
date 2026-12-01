# Release trains

![Animated release-train diagram: ready changes enter the scheduled candidate while late work waits for the next departure](../assets/animations/release-trains.gif)

<details>
<summary>Pause and inspect the animation step by step</summary>

GitHub autoplays the GIF above without playback controls. Expand a checkpoint below to hold that stage on screen.

<details>
<summary>Step 1: Integrate continuously between departures</summary>

![Checkpoint 1: Integrate continuously between departures](../assets/animation-steps/release-trains/step-1.png)
</details>

<details>
<summary>Step 2: Set a cutoff and readiness checklist</summary>

![Checkpoint 2: Set a cutoff and readiness checklist](../assets/animation-steps/release-trains/step-2.png)
</details>

<details>
<summary>Step 3: Select ready changes for this train</summary>

![Checkpoint 3: Select ready changes for this train](../assets/animation-steps/release-trains/step-3.png)
</details>

<details>
<summary>Step 4: Test one release candidate and ship it</summary>

![Checkpoint 4: Test one release candidate and ship it](../assets/animation-steps/release-trains/step-4.png)
</details>

<details>
<summary>Step 5: Keep late changes safe for the next train</summary>

![Checkpoint 5: Keep late changes safe for the next train](../assets/animation-steps/release-trains/step-5.png)
</details>
</details>

A release train ships on a predictable schedule. Changes that are ready make a departure; changes that miss the cutoff wait for the next train. A train is a planning and scope policy, not a particular branch topology.

## Typical workflow

1. Integrate changes continuously on the team's shared branch.
2. Set a scope cutoff and define release-readiness checks.
3. Select only changes that meet the criteria; disable or exclude unfinished work.
4. Build and test a release candidate. Use a short-lived release branch if the candidate needs isolated stabilization.
5. Publish the release from a traceable commit/tag and immutable artifact.
6. Track fixes and train metrics; repeat on the agreed cadence.

## Fits well when

- Customers, operations, app stores, hardware, or downstream teams need a known release calendar.
- Work can integrate continuously even when not every change is shipped on the same date.
- Predictability matters more than releasing every merged commit immediately.

## Drawbacks and alternatives

- **Compared with continuous deployment:** A schedule makes coordination predictable but delays ready changes until the train and adds a scope cutoff.
- **Compared with Gitflow:** The train gives a cadence without requiring `develop` and permanent release branch mechanics. It relies on integration discipline and safe scope selection.
- **Compared with a release branch for every train:** A train can ship from a validated trunk commit/tag with no extra branch when no stabilization line is needed. A branch helps when fixes must be isolated during a meaningful test window.
- A missed cutoff can become a recurring delay if teams routinely deliver large changes late. Reduce batch size and clarify readiness rather than weakening checks.

## Guardrails

- Publish cutoff, readiness criteria, release owner, and rollback decision path.
- Track the exact commits and artifacts in each train.
- Make changes independently selectable using compatible design or controlled feature flags.
- Define whether urgent fixes go into the current train, a patch release, or both.
- Do not confuse a branch called `release` with the release-train process itself.
