**Restore** puts the DRAFT back: `cue_restore {deckId, discard: true}` drops unpublished
changes (draft ← live), `{digest}` or `{versionId}` puts it back to that point, and
`files: ["slides.tsx"]` narrows the move to those files (with
`restoreDeletedContentKeys: true` to bring their copy back).

It goes through the same validation gate a submit does, so it answers with a `jobId` —
poll it with `job` — and the promote appends a NEW history entry (`via: "restore"`). It
does not change what readers see. If the draft already matches, you get `alreadyClean` and
no job.

**Selective revert.** `cue_restore {files: ["slides.tsx"]}` (CLI `--file`) combines with any
one of the three selectors and moves ONLY those files back, keeping every other draft change
— the undo for "I deleted a slide AND rewrote the intro, and only want the slide back". A
file the target does not have is deleted from the draft. Partial reverts record no
`restored_from` digest, because the draft is then a mix of two revisions rather than a copy
of one. In the studio's Compare view the same thing is a button per changed file (Source
lens); single copy cells revert there too, through the overrides lane rather than the gate.

**Restoring a deleted slide's copy.** Add `restoreDeletedContentKeys: true` (CLI
`--restore-copy`) alongside `files` and the keys that point's `content.ts` has and the draft
no longer does are spliced back in too — otherwise a slide restored through `slides.tsx`
renders `⟦points.title⟧` where its copy used to be. Only the missing keys are added; every
other line of your `content.ts` is left exactly as you wrote it, and the answer lists what
came back in `contentKeysRestored`.

**Set live** is the reader-facing one: `cue_set_live {deckId, versionId}` re-points the
published artifact at an earlier version (and, by default, restores the draft to match, so
the deck does not immediately read as "published · edits"). It changes what everyone with
the link sees the moment it lands — do it when the user asks for it, not on your own
judgment.

**Version numbers (D361).** Every ORIGINAL publish gets an ordinal — v1, v2, … — shown on
`cue_history` entries (`ordinal`) and used by people when they say "the one I sent on
Tuesday". A set-live adds a history entry that reads "same as vN" (it carries `sameAs`, the
original's id, and never a new number). An entry's `createdAt` is the commit time. Say "v3",
not a version id, to the user.

**Viewing an older version by URL.** `/view/<deckId>?v=<number>` serves that published
version to the owner, a co-editor (`edit` grant), and anyone whose grant carries `history`
(the grant's meaning: "may browse this deck's published versions" — the list and `?v=`,
NOT revisions, diffs or restore). Everybody else simply gets what they would get without
`?v=`; there is never a "no such version" answer that leaks existence. The viewer shows a
Versions pill and drawer to those who may browse, and exports are hidden while browsing an
older version. Presenter surfaces (`/live`, room tokens) ignore `v`. The same list is
`GET /api/decks/<deckId>/versions` (session-based, same policy, `404` for anyone else):
`{ current, versions: [{ ordinal, id, createdAt, sameAs?, current }] }`, newest first.

