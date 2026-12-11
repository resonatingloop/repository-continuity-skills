# Repository Continuity status

> **Continuity role:** operational checkpoint
> **Status:** current
> **Last verified:** 2026-12-07
> **Owns:** verified current state, active work, known gaps, and next useful action
> **Update when:** a meaningful stopping point changes any of those facts

## Verified checkpoint

Plan illustrates a transition by following a withdrawn draft into its next
revision. Close uses the same example to show how to report what a store check
actually observed. The saved-spec companion handoff now brings the practical
finding back to the owner and identifies which items any review marks cover.

Verification performed:

```text
python3 -m unittest discover -s tests -v
python3 skills/manage-project-docs/scripts/check_docset.py .
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py skills/manage-project-docs
```

Evidence of success:

```text
17 tests passed. The document checker reported zero errors and warnings. The skill package passed validation.
```

## Working now

- Six continuity operations, two agent routers over one shared core
- Codex saved-spec handoff to an available visual-companion skill; separate local output and unchanged atlas
- Checker fixtures: healthy, drifted, close-residue
- Static change-atlas renderer and responsive local HTML template
- Renderer fixtures: freshness, tampering, hostile prose, image containment,
  source identity, safe overwrite, and legacy specs
- Public-safe accepted and retired specs are explicitly allowlisted for Git
- Close eval fixture in the private eval workspace (D-002, D-008)

## Incomplete or broken

- Close eval is one run per condition, not a three-run benchmark
- The new automatic companion handoff needs its first fresh-session saved-spec use
- Broader Plan and Promote field coverage remains unverified
- The current task did not reverify live owner-approval or rendered-companion behavior
- Independent review of the HTML trust boundary remains a release gate
- Draft, rejected, and generated spec artifacts remain ignored unless deliberately promoted
- `/skills-claude` is gitignored; Claude router edits are local only

## Active work

- Accepted spec: none
- Current focus: first-use proof of the saved-spec companion handoff
- Blockers: none

## Next useful action

ask the codex variant to draft the next material spec with the companion skill
available. confirm it selects a supported instrument without a second prompt,
then inspect the companion, atlas, and source revision together.

## Re-entry notes

- Configuration required: none
- Persistent state: Git worktree only
- External dependencies: none for unit tests and checker
- Local proof artifact: `build/change-atlas/004-change-atlas.html` (ignored)
- Recovery warning: close eval runs live outside this repository
