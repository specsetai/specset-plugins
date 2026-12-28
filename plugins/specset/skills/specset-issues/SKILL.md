---
name: specset-issues
description: Use when running a Specset project's checklists (design quality, constructability, value engineering and other reviews) or working with its design-review issues from the CLI — copying a checklist or template into a project, starting a run with its instructions, listing the issue queue by severity, tier, or verification state, and reading each issue's verdict.
allowed-tools: Bash Read AskUserQuestion
---

# Specset Issues

Design reviews (Design Quality Review, Project Review, checklist runs, and the retired Deep Design Review and Drawing Coordination Review) and issue-finding skills file **issues** on a project. Each issue can be **verified** by an adversarial agent that re-reads the cited sheets and sections and records a verdict — `Confirmed` or `Rejected` — with a short justification. New review issues are verified automatically; skill-run issues, issues filed before verification existed, and issues whose runs ended without a verdict are verified on demand.

## Running a checklist

A checklist is a fixed list of checks the agent works across a project's documents, filing what it finds as issues. Each run records a result for every check, and a later run with the same instructions carries forward the results nothing has changed since.

```bash
specset checklists list --project <projectId>                     # the project's checklists, each with its latest run
specset checklists list --templates                               # the organization's templates
specset checklists copy --project <projectId> --from <templateId> # copy a template or another project's checklist in
specset checklists run <checklistId> --checks AR-02,ST-01 --coverage Medium \
  --instructionsFile run.md                                       # prints the run, its thread, and the run's page
specset issues list --project <projectId> --thread <runThreadId>  # the run's issues
```

- Copy an organization template into the project before running it; a template doesn't run on its own.
- A checklist's saved instructions carry its own rules, such as what to leave out and how to file a repeated condition. `--instructions` / `--instructionsFile` add this run's context after them: the project, its design stage, the documents it holds and lacks, and any sheets to leave out. `--replaceInstructions` runs with the given text alone, in place of the saved instructions; use it only when that text restates the rules too.
- `--checks` takes check codes or ids; leave it out to run every check. Pick the checks the project's documents can answer, such as leaving out checks that compare against disciplines or specifications the project doesn't hold.
- `--coverage` sets how much of the project each check reads: Medium (the default) reads the likeliest places. High reads more, and Max reads every place a check reaches; both are for superadmins, and anyone else gets Medium only. A later run at a higher level goes on from a lower one, visiting only the places it left. `--budget <usd>` stops a run from starting new visits once it has spent that much on models.
- Checklist and project arguments take ids or the page links copied from the app.

## Reading the queue

```bash
specset issues list --project <projectId>                                   # active, non-Cleanup issues
specset issues list --project <projectId> --severity High,Medium --notVerified --limit 500
specset issues list --project <projectId> --thread <reviewThreadId> --json  # one review's findings
specset issues list --project <projectId> --thread <runThreadId> --org <slug>  # a skill run, by the id agent chat printed
```

- `--severity` takes a comma list (`High`, `Medium`, `Low`); `--notVerified` keeps only issues with no verdict; `--archived` switches to the archived set.
- `--thread` matches the thread and every review thread under it: a skill's issues belong to its delegated review, so the run id `specset agent chat` prints finds them directly. `--org` pins the organization like the other commands.
- Cleanup-tier issues (real but self-resolving, kept out of the review queue) are excluded unless you pass `--includeCleanup` — the same rule the app's default queue uses.
- The table shows `#number severity tier verdict title`; `verdict` is `Confirmed`, `Rejected`, `verifying` (run in flight) or `unverified`. `--json` returns the full rows including the originating review thread.

## Verification

Verdicts come from the app's own verification runs: new review issues are verified automatically, and a member can start verification for an individual issue from the issue in the app. `specset issues list` shows the verdict on every row (`--notVerified` to find the ones still waiting).

## Correcting a Key Point

An issue's key point is the short headline the issues list and the issue's flyout lead with. It is generated from the issue's title, description, fix, type, references and drawing marks. To replace one, set it with `updateIssue`. It stays until one of those changes, and then a new one is generated.

Set it once the issue's own key point has been generated for its current text, and in an update of its own: the location and evidence are generated with the key point, so `updateIssue` refuses a key point while they are still being generated or when the same update changes the text.

```bash
specset api -F id=<issueId> -F keyPoint='Shorten drilled piers from 40 to 30 feet' \
  --query 'mutation($id: ID!, $keyPoint: String) { updateIssue(input: { id: $id, keyPoint: $keyPoint }) { issueNumber keyPoint } }'
```
