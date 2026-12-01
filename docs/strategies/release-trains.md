# Release trains

## Step-by-step walkthrough

<details>
<summary>Step 01 — Integrate continuously between departures</summary>

![Step 01 of 05: Integrate continuously between departures](../assets/strategy-steps/release-trains/step-01.png)
</details>

<details>
<summary>Step 02 — Set a cutoff and readiness checklist</summary>

![Step 02 of 05: Set a cutoff and readiness checklist](../assets/strategy-steps/release-trains/step-02.png)
</details>

<details>
<summary>Step 03 — Select ready changes for this train</summary>

![Step 03 of 05: Select ready changes for this train](../assets/strategy-steps/release-trains/step-03.png)
</details>

<details>
<summary>Step 04 — Test one release candidate and ship it</summary>

![Step 04 of 05: Test one release candidate and ship it](../assets/strategy-steps/release-trains/step-04.png)
</details>

<details>
<summary>Step 05 — Keep late changes safe for the next train</summary>

![Step 05 of 05: Keep late changes safe for the next train](../assets/strategy-steps/release-trains/step-05.png)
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
