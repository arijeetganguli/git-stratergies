# Trunk-based development

![Animated branching diagram: small changes use short-lived branches and integrate frequently into main](../assets/animations/trunk-based.gif)

<details>
<summary>Pause and inspect the animation step by step</summary>

GitHub autoplays the GIF above without playback controls. Expand a checkpoint below to hold that stage on screen.

<details>
<summary>Step 1: Start from a healthy trunk</summary>

![Checkpoint 1: Start from a healthy trunk](../assets/animation-steps/trunk-based/step-1.png)
</details>

<details>
<summary>Step 2: Create a very short topic branch</summary>

![Checkpoint 2: Create a very short topic branch](../assets/animation-steps/trunk-based/step-2.png)
</details>

<details>
<summary>Step 3: Test and integrate a small change</summary>

![Checkpoint 3: Test and integrate a small change](../assets/animation-steps/trunk-based/step-3.png)
</details>

<details>
<summary>Step 4: Repeat for the next small change</summary>

![Checkpoint 4: Repeat for the next small change](../assets/animation-steps/trunk-based/step-4.png)
</details>

<details>
<summary>Step 5: Keep trunk releasable and deploy when ready</summary>

![Checkpoint 5: Keep trunk releasable and deploy when ready](../assets/animation-steps/trunk-based/step-5.png)
</details>
</details>

Trunk-based development centers work on one shared integration branch (the trunk, usually `main`). Developers integrate small changes frequently, either directly or through short-lived topic branches. "Short-lived" is a team commitment: branches should normally last hours or a few days, not weeks.

## Typical workflow

1. Start from the latest `main`.
2. Make a small, focused change; keep it independently buildable.
3. Run local checks and open a short pull request if review is required.
4. Merge promptly after required review and automated checks pass.
5. Keep `main` releasable. Deploy continuously or release from tagged commits.
6. Use a feature flag or incremental compatible changes when functionality must be integrated before it is ready for users.

Some teams commit directly to a protected trunk. Others require a pull request for every change. The defining practice is frequent integration, not the absence of pull requests.

## Fits well when

- The team can integrate small changes frequently.
- Automated tests and build checks give dependable feedback.
- The product can tolerate continuous delivery or frequent releases.
- Incomplete behavior can be kept safe through design, compatibility techniques, or feature flags.
- There is one primary supported version, or separate release lines are handled explicitly.

## Drawbacks and alternatives

- **Compared with Gitflow:** Fewer branch types and merges, but less built-in isolation for a long stabilization period. If a release must be frozen while substantial testing occurs, add a narrowly scoped release branch rather than adopting every Gitflow branch by default.
- **Compared with long feature branches:** Integration problems appear earlier and changes reach shared code sooner. This requires discipline and a test suite fast enough to make frequent integration practical.
- **Compared with direct commits:** Short pull requests preserve review and audit boundaries, but can create a queue. Direct commits reduce that queue only when the team has suitable trust, controls, and collaboration habits.
- **Feature flags are not free:** They add combinations to test and can accidentally expose unfinished behavior. Set an owner, access rules, and a removal date for each temporary flag.

## Failure handling

- If `main` is broken, stop adding unrelated changes, identify the failing commit or interaction, and revert or fix forward promptly. Keep the break window short.
- If an integrated feature is unsafe to expose, disable its flag or revert the change. Do not rely on a flag to hide security-sensitive code from authorization checks.
- If a release needs independent fixes, create a release branch from the exact release point, document its support window, and send fixes back to trunk.

## Guardrails

- Protect `main` with the checks and review rules appropriate to the repository.
- Keep checks fast; quarantine or repair flaky checks instead of normalizing red builds.
- Prefer small changes and compatible schema/API evolution.
- Set a maximum expected branch lifetime and review queue target.
- Identify a person responsible for restoring a broken trunk.

## When it is not a good fit

It is a poor fit if changes cannot be integrated without extensive coordination, the build cannot be validated in a useful time, or the product requires a long frozen integration phase. Address those constraints first or use a short-lived release branch for the constrained phase.
