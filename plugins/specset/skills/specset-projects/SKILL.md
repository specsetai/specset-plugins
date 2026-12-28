---
name: specset-projects
description: Use when standing up a new Specset project or adding document sets to one — create the project, upload spec/drawing PDFs, monitor processing, and publish them into areas and sets with a publish plan.
allowed-tools: Bash Read AskUserQuestion
---

# Specset Projects

This skill mutates data — confirm the project name and which files belong to it before creating anything. Inline enums, ints, lists, and input objects in the operation text (`-F` is strings-only; Variable Limitations and Schema Discovery live in the `specset` skill).

## Find a project

Use `specset projects list --json` to list the active organization's projects with IDs and links. `--org <slug|id>` pins another organization, `--limit 20` bounds output, and `--archived` lists archived projects. Pass a returned ID or link to other project commands.

## Reading Projects

```graphql
projects(orgId: ID!, archived: Boolean, includeAll: Boolean = false): [Project!]!
paginatedProjects(orgId: ID!, search: String, limit: Int, offset: Int, archived: Boolean = false): ProjectPage!   # { items totalFilteredCount }
project(id: ID!): Project!
```

**`projects` is membership-filtered by default** — it returns only projects where the caller is a project member. Inline `includeAll: true` to list every project in the org. Use `paginatedProjects` with a `search` string to find a project by name.

## Creating a Project

`createProject` does **not** add the creator as a project member, so the new project won't appear in the default `projects` list until someone adds them — fetch it by `project(id)`. The `createProject` mutation takes `userIds` and `teamIds` to add members in the same call; `specset projects create` doesn't, so add them as a second step.

1. Create it with the project command (new projects support drawing graphs automatically):

```bash
specset projects create 'Riverside Medical Center' --json
```

Select the active organization first with `specset org use <slug>`. Pass `--host <url>` to both commands when targeting a specific deployment. JSON output includes `id`, `name`, and `drawingGraphEnabled`. Existing projects qualify when every current sheet supports graph resolution (node version 5 or later); ledger failures do not disable graphs.

2. Get your own user id with `{ me { id } }`, then add yourself (and anyone else the user names) as a member. Leave out the role to give them the default that comes with their org role. When the user names a project role, find it with `projectRoles(orgId: ID!)` (select `{ id name forOutside }`; staff take one with `forOutside: false`) and inline its id in `projectRoleIds`. For Project admin, which isn't listed until someone has it, pass `role: Admin` instead. To add several people or whole teams at once, use `addProjectMembers(projectId: ID!, userIds: [ID!], teamIds: [ID!])` (inline the lists); a team puts everyone on it on the project, and `teams(orgId)` lists them:

```bash
specset api --query 'mutation($projectId: ID!, $userId: ID!) {
  addProjectMember(projectId: $projectId, userId: $userId, projectRoleIds: ["<project-role-id>"]) { id }
}' -F projectId=<project-id> -F userId=<user-id>
```

## Review Settings

Drawing graphs rebuild automatically as project inputs change. Automatic
verification of newly filed review issues is a platform setting managed by
Specset; it does not verify the existing queue. Project Review has no separate
project toggle; its availability in the app comes from the organization's
configured agents.

## Importing Documents

For an existing project, inspect drawing review readiness with `specset projects drawing-graph --project <id> --json`. Add `--rebuild` to queue resolution from already extracted drawing content; this does not start sheet extraction or element backfill. Re-run the command without mutation flags to inspect readiness after the background rebuild. Eligibility is automatic for new projects and existing projects whose current sheets are all at node version 5 or later. Pin `--host` and `--org` when targeting a particular deployment or organization.

Use the document-import command for local files; it uploads them and registers them on the project. Once processing ends, the agent drafts a publish plan for the generated drawing and specification files and, for an upload marked to publish automatically, publishes it as it arranged them:

```bash
specset projects add-docs --project <project-id> ./drawings.pdf ./specifications.pdf --json
specset projects ingest-status --project <project-id> --wait --timeout 1800 --json
```

`add-docs` returns upload metadata and the background bulk action immediately. `ingest-status --wait` follows processing and publication; omit `--wait` for a snapshot. It ends `READY` once everything is published, or `WAITING FOR REVIEW` (nonzero exit) when a publish plan waits for a person: the upload was not marked to publish automatically, or the agent left something unsettled, moved files that are already published or reordered existing sets. While the agent is still drafting the plan it keeps waiting, and its JSON carries `publishPlan` (`pending`, `drafting` or `waiting`) and `needsReview`. Every `projects` command takes `--org <slug|id>` for a project outside the active organization, and `--host`. Processing extracts each document's outline and content, indexes it for search, and splits it into candidate spec files and drawing files by page range. The status command checks workflow completion and file publication; use drawing-element or graph tools to inspect content quality.

`add-docs` puts files at the top of the project's documents. What each becomes goes by its name there:

- **No document has its name:** a new document.
- **A document has its name:** the next version of that document. The new version is the current one for search, reviews and links; the earlier ones stay readable, and only the newest version's drawing and specification files can be published. A file identical to the current version adds nothing, so running the command again with the same files is safe.
- **Two or more documents share its name:** a new document, since it can't tell which one is meant.

Pass `--keepBoth` to add files whose names are taken as separate documents, with a number in the name (`Plan (2).pdf`). Ask the user when a file with a taken name may be something else than a newer version. A new version of a document under another name, or in a folder, is added in the app (the document's menu, Upload new version).

JSON carries `documents` with each file's `outcome` (`NewDocument`, `NewVersion` or `Unchanged`; null while it is still being saved or when it failed, with `error`), `versionNumber` and `documentId`. `skippedCount` counts the unchanged ones.

### `autoImport`: publish automatically or review first

Either way the files land **unpublished** and the agent drafts the project's publish plan when processing ends. `autoImport` decides whether a person reviews it first:

- `autoImport: true` (the `add-docs` default) — the upload's files are published where the agent's plan places them (its new areas, its sets, the confirmations it gave), whatever else the project's plan holds. What the agent left unsettled (an error, a confirmation left open), its changes to what is already published (moves of published files, a new order of existing sets) and other uploads' files wait for a person in the plan, and `ingest-status --wait` then ends `WAITING FOR REVIEW`. If the agent cannot draft the plan at all, the upload is published into the project's newest set, as before plans.
- Pass `--noAutoImport` to `add-docs` — the plan always waits for review. Use it when the user wants to look before anything is published. The raw `createProjectDocuments` API leaves `autoImport` off when it is omitted.

A plan that waits is reviewed and published in the app (the project's Documents page), or replaced with one of your own (below).

Ask the user when their intent is ambiguous — this choice changes what gets published. The input also supports folders: `parentFolderId` / `newFolderName` for flat imports, or `folderTree` + `files` to mirror a directory structure — introspect `CreateProjectDocumentsInput` for those shapes. That mutation always adds separate documents. `uploadProjectDocuments` takes the same folders and can add versions: ask `documentUploadMatches` first what each file would be.

## Publishing With a Plan

Processing splits each document into drawing files and spec files, which stay unpublished until they are put in a set. `specset projects publish` publishes them as one **publish plan**: the areas the files belong to, the sets they go into and their precedence, each file's place, and the files left out. The server checks the whole plan, applies it in one step, and starts processing.

### 1. Read what is unpublished

```bash
specset projects publish --project <project-id> --dryRun          # add --json for the full signals
```

`--dryRun` with no plan publishes nothing. It prints the project's areas and sets (highest precedence first, each with its published files and how many of a file's sheets are still current) and, for each unpublished file, its id, sheet counts by number prefix, issue date, source file and folder, and the sheet numbers it shares with other unpublished files and with published sheets (by set and area, with how many share a title). For a spec file it says whether it is an amendment and of which base. It also flags files still processing, repeat uploads, and files an earlier plan left out.

### 2. Decide the plan

- **Areas.** An area is a building whose sheets (or sections) are numbered independently. Use drawing areas when two buildings share sheet numbers under different titles: one area per building. Sheets in **no area** are shared by every area: reviews and searches within an area fall back to them, and coordination checks compare them against every area. So site-wide disciplines (civil, landscape) go in no area, while a building's general (G-) sheets stay in its area. Use spec areas only when buildings have their own project manuals; one manual for the project goes in no area.
- **Sets and precedence.** A set is one issue. Put what was issued together in one set with its issue date. An addendum, bulletin or ASI is its own set above the base; new sets go on top. Where a sheet is published more than once in an area, the highest-ranked file's revision is current.
- **Specifications.** A section is conformed from its area's files: the highest complete specification that holds it, plus every amendment ranked above. Amendments go above the base they amend, later ones above earlier ones, in the base's area.
- **Leave out** equipment manuals, vendor drawings and reference documents: list them under `unpublished` with the reason.

### 3. Publish

For files that all go into one set, name them on the command line (a set flag takes an existing set's id or title, or a new title for a new set):

```bash
specset projects publish --project <project-id> --dryRun \
  --drawingSet 'Issued for Construction' --issuedAt 2026-03-14 --drawingArea 'Hospital' <fileId> <fileId>
```

Drop `--dryRun` to apply. Only the files named are published. `--specSet` and `--specArea` do the same for spec files.

Keep project numbering for a project manual, later addenda and DOT specifications. Give independent manuals such as EM 385-1-1 and UFC 3-301-01 a set each with `--separateNumbering`, even on the first upload. In a JSON plan set `separateNumbering: true` on the spec set. Use that set's id for later editions. If a split needs confirmation, leave it for a person to publish in review.

```bash
specset projects publish --project <project-id> --dryRun --specSet "EM 385-1-1" --separateNumbering <spec-file-id>
```

For anything more (several areas, several sets, an order of amendments, files left out), write a plan file and pass `--plan plan.json`, first with `--dryRun`:

```json
{
  "drawings": {
    "areas": [{ "title": "Hospital", "reason": "81 sheet numbers repeat between the two buildings." }],
    "sets": [
      {
        "title": "Issued for Construction",
        "issuedAt": "2026-03-14",
        "files": [
          { "fileIds": ["<hospital file ids>"], "area": "Hospital", "reason": "Hospital sheets." },
          { "fileIds": ["<plant file ids>"], "area": "Central Energy Plant", "reason": "Plant sheets." },
          { "fileIds": ["<civil file ids>"], "area": null, "reason": "Site-wide: shared by both buildings." }
        ]
      }
    ]
  },
  "specs": {
    "sets": [
      {
        "title": "Addendum 1",
        "issuedAt": "2026-04-02",
        "files": [{ "fileIds": ["<addendum id>"], "area": null, "reason": "Amends the project manual." }]
      },
      {
        "title": "Project Manual",
        "issuedAt": "2026-03-14",
        "files": [{ "fileIds": ["<manual id>"], "area": null, "reason": "One manual governs both buildings." }]
      }
    ]
  },
  "unpublished": [{ "fileIds": ["<equipment manual id>"], "reason": "Vendor drawings, not project drawings." }]
}
```

- A set entry has `setId` (an existing set) or `title` (a new one, with optional `issuedAt`). `files` lists groups of file ids, highest precedence first; each group has an `area` (a title, created if new, or `null`) and a `reason`.
- `placement: "Superseded"` puts a group below the set's published files, for an issue older than what is published.
- `setOrder` (every set, highest first: existing ids and new titles) is only for changing precedence. Left out, existing sets keep their order and new sets go on top.
- New sets rank in the order listed, the first highest, above the sets the project has: list an addendum's set before its base's.
- `moves` (under `drawings` or `specs`) moves published files: `{ "fileIds": [...], "area": "Hospital" }` puts published drawing files in an area, for a first building published with no area before a second arrived (their sheets move in place and keep their links and history; list every file that revises the same sheets in one entry). `{ "fileIds": [...], "set": "<set id or new set title>", "above": "<file id>" }` puts published files in another set, or at another place in their set (`above` or `below` a file of that set; with neither, files that change set go on top). The check says how many sheets or sections change hands and asks for `"confirm": ["ChangesCurrent"]` on the move when any do. Sets synced from an integration cannot be changed, and spec files cannot change area.
- Drawing groups take `includeExcludedSheets`: whether sheets stamped superseded or void are published too. Set it on every group (`false` publishes only the sheets in force); left out, the file keeps its upload setting, which is usually to include them.
- Spec groups also take `isAmendment` (to override the detection) and `specDivisionId`.

The dry run prints what blocks the plan and what each group would do: sheets that become current, sheets it replaces and in which set. An effect that is right in one situation and a costly mistake in another needs a **confirmation**: the error names it (`SupersedesInSet`, `ReplacesDifferentSheets`, `SameSheetsInOtherArea`, `OverlapsSharedSheets`, `ReplacesSpecsBelow`, `AmendmentWithoutBase`, `ReordersSets`) and says what the alternative is. Check the effect against the documents, then add it to the group's `confirm` list (`--confirm <name>` with flags; `ReordersSets` goes in the section's own `confirm`, beside `setOrder`). Two buildings that replace each other's sheets need areas, not a confirmation. A plan file with a field the format does not have is refused, so a misspelt option cannot be dropped silently.

Applying prints the areas and sets created and the files published. Follow processing with `specset projects ingest-status --project <project-id> --wait --allowUnpublished`: without `--allowUnpublished`, readiness waits for every file to be published, which never comes when a plan leaves some out. With it, the project is ready once something is published and no publish plan is still open for the rest. If processing could not be started for some files, they are published already: run `specset projects publish --project <project-id> --resume <plan-id>` to start them (`--resume` takes an applied plan only). Exit status is nonzero when a dry run's plan is blocked or processing is still owed.

Confirm the plan with the user before applying it: publishing is visible to the whole project. One correction to a published set (a retitle, moving one file) is still a raw mutation through `specset api`: `updateSpecSetPrecedence(projectId, specSetIds)`, `assignDrawingFilesToDrawingSet(drawingSetId, drawingFileIds)` and their counterparts.

## Downloading Project Material

`specset projects hydrate` pulls a project's source material into a local directory so an agent (or a person) can read the PDFs directly instead of fetching sections one at a time:

```bash
specset projects hydrate <projectId|link> --out ./pier-romeo            # specs/, drawings/, docs/
specset projects hydrate <projectId|link> --out ./pier-romeo --include specs,drawings
specset projects hydrate <projectId|link> --json                         # default --out: ~/Specset/<host>/<project-name>-<projectId>/
```

- `specs/` holds one PDF per spec section (`<number> - <title>.pdf`), `drawings/` one PDF per drawing sheet (`<sheet> - <title>.pdf`, the rendered image for legacy sheets), and `docs/` the project's other documents (reports, permits, manuals). The spec book and drawing set PDFs themselves are not repeated under `docs/` — fetch a whole book with `specset specs download <ref> --asset book` when needed.
- Re-run after new documents are processed. The CLI skips a section or sheet when its link and file size still match the workspace manifest.
- `--json` returns `{ projectId, out, files: [{ path, kind, ref, bytes, sha256 }], skipped, failures }`; `ref` is the public link of the source entity. Keep the full link, including `rev` when the downloaded sheet or section can be matched to a revision. **Cite that link, never the local path**, when reporting findings from a downloaded file.
- Large projects can be hundreds of files; start with `--include specs` when only the specifications matter. A non-zero exit means some downloads failed — re-run the same command to retry just those.

## Archiving and Deleting

- **Prefer `archiveProject(id: ID!)`** — reversible via `unarchiveProject(id: ID!)`. Archived projects drop out of default lists but keep all data.
- **`deleteProject(id: ID!)` permanently destroys the entire project** — documents, specs, drawings, submittals, RFIs, everything. Confirm with the user, naming the exact project, before running it. If they just want it out of the way, archive instead.

## Troubleshooting

- Authorization error on a mutation — the user lacks that permission; the same rules as the UI apply. Surface the message, don't retry.
- A freshly created project "missing" from `projects` — that's the membership gotcha above, not a failure.
- A document reports a failed processing status on the BulkAction — report it to the user; re-uploading is their call.

Hydration records each file's Specset link, version id and checksum in `.specset/manifest.json`. Inside a local run's workspace (`specset agent serve` with **Native tools** on) the single `… download` commands record there too, and a version already present is not fetched again.
