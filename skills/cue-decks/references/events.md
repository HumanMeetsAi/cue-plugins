## Calls: a call for decks, entered with published decks (D362)

A **Call** is a call for decks — a hackathon, a pitch round, a class assignment: a brief, a
deadline in a stated IANA time zone, and an entry mode. People ENTER a Call with a published
deck of their own. **Entering is not submitting**: `cue_submit` stays the draft → validation-gate
step; a Call only ever sees published versions.

- **Organizer** — `cue_call_create {title, deadlineAt, tz, entryMode, allowList?, brief?,
  templateDeckId?, maxEntries?}` opens one. Calls are not part of any plan: cue enables them per
  account on request, so a `needs_grant` refusal means tell the user to write to the address in its `contact` field to have Calls turned on —
  do not retry, and do not suggest upgrading. `maxEntries` defaults to (and is capped at) the entries
  limit on that grant. `entryMode`: `link` (anyone with the link, or who types the slug on `/call`),
  `allow_list` (only the emails and `@domains` in `allowList`), `secret_key` (a `?k=` link — the
  result's `secretLink` is shown ONCE: relay it to the user then). Share the returned `link`.
  `cue_call_entries {call}` reads the table — every entry with its status (`active`,
  `withdrawn`, `replaced`), entrant emails, judges' opens and the roster; `format: "csv"` gives
  the same rows as CSV. Judges calling it get active entries without emails. Judges, the roster,
  closing and archiving are in the Call's page on cue.
- **Deciding (D370)** — an organizer records a decision on an active entry with `cue_call_decide
  {call, entryId | deckId, decision, note?, organizerNote?}`: `decision` is `pending`, `shortlisted`,
  `accepted`, `declined` or `waitlisted`. The ENTRANT sees the decision and `note` (at most 500
  characters) on the Call page; `organizerNote` (at most 2000) is private to the Call's organizers —
  never the entrant, never a judge. Back to `pending` clears the decision time; an empty string
  clears a note. A judge is refused `organizer_only`. Deciding sends no email and changes nothing
  else: before the deadline the entrant may still withdraw or replace (a replacement keeps the
  decision and both notes). The entrant sees `note` only once the decision is not `pending`. `cue_call_entries` rows carry `decision` for organizers; the CSV gains `decision`
  and `decided_at`. Confirm the decision with the user before recording it — the entrant sees it.
- **Participant** — publish the deck first (`cue_publish`), then `cue_call_enter {call: slug,
  deckId, team?, members?, key?}`. One entry per person per Call: entering again before the
  deadline replaces it. `cue_call_withdraw {call, deckId}` pulls it out until the deadline. While
  the Call is open an entered deck takes no publish slot and cannot be deleted (withdraw first);
  unpublishing stays allowed. Entering is free for everyone, on every plan.
- **The deadline is a cut, not a lock.** Publishing after it is allowed. Each entry's **counting
  version** is the deck's last original publish at or before the deadline; organizers and judges
  land on it, and later versions show to them marked "after deadline" (hidden if the organizer
  closes the Call). So the edit loop does not change near a deadline — just publish in time.

## Programmes: a conference run of show built on Calls (D370)

A **Programme** is an event's run of show: stages, slots (a talk title, a speaker, a time), roles
and holds. A Call attached to it is the speakers' **slides deadline**; an entry in that Call binds
to the speaker's slot, and the slot's version is what plays on the day.

- **Organizer agent** — `cue_programme_create {title, tz, brief?, startsOn?, endsOn?, venue?, account?}`
  (Programmes are enabled per account: a `needs_grant` refusal with `capability: "programmes"`
  means tell the user to write to the `contact` address — do not retry). **In a team (spec 28)**:
  `account` on `cue_programme_create` is `"personal"` or a team id (`cue_accounts`); omitted, the
  programme lands in your token's default team, else the user's personal account. A team programme
  is the TEAM's: the team's Programmes grant is the gate (the user must be an editor or admin of
  it), they become its first organizer and every admin of the team organizes it too. A team they may
  not create in gets the same `needs_grant` refusal — never a personal programme instead; ask
  before retrying with `account: "personal"`. A held editor or admin gets 403 `code: "held"`. When
  the token's default team (or the web's acting team) lacks Programmes but the user's own account
  has them, the refusal is `team_needs_grant`: with the user's yes, pass `account: "personal"`. Programme rows and views of a team programme carry
  `account {type: "team", id, name}` and `organizerEmail: null`; rows without `account` are
  personal. An organizer's view of a team programme also lists `teamAdmins: [{email}]` (the team's admins, who
  organize it with no roster row) and marks roster rows `outsideTeam: true` for people outside the team.
  Only a team admin, or the editor who created the programme, may add an organizer from
  outside the team (`outside_organizer`, 403 — committee and stage need no such standing); a team
  that still owns a programme cannot be archived (`team_has_programmes`, 409, in the app). A
  standalone Call is always the user's own; a programme Call belongs to its programme's account.
  Then open the slides Call with `cue_call_create {…, programmeId}` — it needs the programme's
  grant, not a Calls grant; usually `entryMode: "allow_list"`. Load speakers with `cue_programme_import {programme,
  csv, callId?}`: a header `name,email,title,format,track` (+ optional `stage,starts_at,ends_at`,
  ISO times with an offset); each row upserts a planned slot keyed on (email, title) and adds the
  email to the Call's allow list, so re-importing a corrected sheet is safe. Report the result's
  `skipped` lines to the user. A result with `notice.code: "mail_capped"` saved the slots but held
  some speaker emails back (a daily limit on new addresses): tell the user they go out later.
  `cue_programme_slots {programme}` lists slots with `versions
  {counting, latest, approved, stage}` (stage = what plays: approved, else counting — or latest when
  the programme's `alwaysLatest` is on); `action: "upsert"` adds or edits slots. When an entrant's
  email differs from the slot's, bind by hand with `cue_programme_bind {slot, entry}`; approve what
  plays with `cue_programme_approve_version {slot, ordinal | "latest"}` — confirm with the user
  first (a stage member may approve "latest" on their own stage only; the slot's `approval` names
  who approved). **The rest of setup is yours too (D440)**: `cue_programme_slots` takes one slot
  (`slot`) with `action` `"move"` `{stageId?, startsAt?, endsAt?}`, `"unbind"`, `"cancel"` (emails the
  speaker — confirm first) or `"restore"` (a cancelled slot back; `not_cancelled` otherwise);
  `cue_programme_stages {programme, action: list | create | rename | screens | remove}` (`screens`
  sets the stage's ordered `screenIds`, the user's own screens or ones shared with them, and on a team's
  programme a screen of the team only with manage on it (an admin or editor of the team, or a manage grant) — read the ids
  and names with `cue_programme_screens {programme}` (read-only; `screens` lists exactly what the action
  accepts, each with `online`, `shared` and the stages it is on, plus each stage's `screenIds`; empty for
  committee and stage members), confirm the choice with the user, and report a `screen_not_owned` warning); `cue_programme_team {programme, action: list | add | stage | remove,
  email?, role?, stageId?}` (`stage` sets or clears a stage member's own stage; confirm who gets access
  with the user); `cue_programme_holds {programme, action: list | add | edit | remove}` (what a stage
  shows between talks: `idle`, `deck` — one of the user's decks (on a team's programme also one of the
  team's decks, for the team's editors and admins; it shows on the team's screens and on screens an
  organizer who is an editor or admin of the team manages — never an outside organizer's; there a team's
  screen shows a person's deck only when it is public), `slide` to hold on, `loop: true` to loop it — or `up-next`); `cue_programme_update {programme, …settings}` (`title`, `brief`,
  `startsOn`, `endsOn`, `tz`, `venue`, `alwaysLatest`, `autoCloseOnHandBack`, `published` true/false,
  `eventQr` — each stage then also offers a whole-event QR for posters, and ANYONE holding it can follow
  every talk on that stage until the programme ends, at most 7 days from its first day (D448): say so and get the user's yes before turning it on).
  `archived: true` is ONE-WAY — it ends every live room and freezes the programme — and needs
  `confirm: true`: send it only after the user explicitly said to archive. Every write is the
  organizers' (committee and stage members get `organizer_only`). On the day, `cue_programme_status
  {programme}` (read-only; organizers, stage and committee members) shows per stage what is on stage,
  what is next with its readiness, the hold, the screens and `gaps` (`late_start`, `display_detached`,
  `not_preloaded`, `not_approved`): report the gaps to the user; it carries no link or code, and acting
  on them is the people's at the console. Programme organizers are
  organizers of its Calls (`cue_call_entries`, `cue_call_decide`);
  committee members are its judges. **Recap term (D374)**: `cue_call_create {…, programmeId,
  recapTerm: true, recapTermNote?}` asks the speakers to agree, optionally, that the organizers may
  publish the recap of their talk; a speaker who agrees lets the organizers' share of that talk (after
  the event) open its RECAP — never the deck or the transcript — to the share's audience even when
  the deck is gated. Only ask for it when the user wants it. It can be turned off later, not turned on
  or reworded once the Call has entries; `cue_call_entries` rows carry `recapConsentAt` for
  organizers. Each slot also carries `readiness` (`booked`, `preloaded`,
  `warnings`: `terms_block_room` — the deck's reading terms keep the room invitees-only;
  `screen_not_owned` — nobody on the programme owns the stage's screen; `not_preloaded` — the
  screen does not hold the stage version within the hour): report red ones to the user. `remote`
  (`pairedAt`, `readyAt`, `devices`) says whether the speaker has paired a phone and said "ready" —
  read-only; pairing is the speaker's own tap on cue, never an agent's. **The day
  itself is not yours to run**: organizers and stage members start, hand back, close, put back and
  reopen slots from the stage console, the kiosk and the phone remote — there is no tool for it;
  never try to start a talk for a programme. To print or post a stage's audience link, use the per-stage live page
  `<link>/live/<stageId>` (one permanent address per stage: it follows whatever talk is on that
  stage and shows the up-next card between talks; `GET /api/programmes/<slug>/stages/<stageId>/live`
  is its public read, once the programme is published; it opens the talk at the deck's own gate — the
  in-room QR with the room pass is printed by organizers from the stage console, never by you). Sharing a finished talk's recap is the
  organizers' own click on the programme page — no tool.
- **Speaker agent** — `cue_talks` with no `deckId` returns `{ upcoming }`: each slot with its
  programme, stage, times, the Call (`call.slug`, `call.deadlineAt`), the bound deck, the version
  ordinals, `phase` (`deliver` — enter the Call with a published deck; `delivered`; `cut` — the
  deadline passed; `day`) and `late`. To deliver: publish the deck, then `cue_call_enter {call:
  call.slug, deckId}`; its result carries the fixed `consent` line (entering means the version may
  be presented in the slot and followed by the room) — relay it to the user before entering. When
  the Call carries a recap term (the Call page shows it; the enter result's `recapTerm`), ASK the
  user and pass `recapConsent: true` only on their explicit yes (`false` declines — optional, the
  entry stands either way; omitted on a replace keeps the earlier answer). The speaker can give or
  withdraw it at any time on the Call page; never change it for them. A
  listed speaker on a free account may author and publish ONE deck for the slot (the first it
  submits, imports or copies from the Call's template after being listed) and may connect an
  agent (a token or OAuth connection) to do it; that connection authors the same one deck and
  nothing more. On it: submit, the draft file tools, asset uploads (`cue_request_upload`), publish,
  rename and resolving notes — not review links, editions, grants, talks, settings or documents. Any other deck or action gets
  the author-plan refusal — say so, do not retry. The speaker's web home shows the same slots as an "Upcoming" strip.

