# Integration: Spokeo opt-out (guided, owner-executed)

**Status:** Guided submission implemented. **The tool guides and tracks; the owner submits.** There is no browser automation against spokeo.com and no network access in this code path.  
**Last tested:** not yet tested against the live site — packet built from the documented flow as of 2026-11; owner rehearsal pending. The email-confirmation loop is now tracked per listing in the packet and the rehearsal runbook below is written; neither has been verified against the live site.

## Workflow

1. **Discovery (owner, manual):** search spokeo.com for your name variants (and city/state) in your own browser; copy each matching listing URL into your gitignored profile file (e.g. `captures/profile.local.json`; synthetic example at `tests/fixtures/spokeo/owner_profile.example.json`). Never commit a real profile. The task ID argument is optional on the broker submit commands: omitting it auto-creates a new task in the `discovered` state.
2. **Submit** — `zwip submit-spokeo [task-id] --profile <path>` validates the profile (every listing URL must be an `https://` URL on `spokeo.com` or `www.spokeo.com`; an empty listing list is rejected with instructions to run discovery first), then walks you through the packet in the terminal:
   - *Find your listings* — search guidance using your name/city/state variants (the actionable URLs come from the validated profile).
   - *Opt out of each listing* — for each listing URL, in order: go to https://www.spokeo.com/optout, paste the listing URL, enter your contact email, solve the CAPTCHA yourself, submit.
   - *Confirm by email* — one checklist entry **per listing**: Spokeo emails a separate verification link for each opt-out request, and the request is **not processed until you click that link**. Click each listing's link during this section, **before** the typed gate — the walkthrough does not record `submitted_by_owner` until you type `I SUBMITTED` after this section. If a confirmation email has not arrived yet, interrupt the walkthrough (Ctrl-C) and re-run the same command later; your approval stays recorded and nothing is submitted twice.
   - Closing note: listings can reappear as new data is ingested; re-check quarterly.
3. The packet is displayed in the terminal only — never written to disk, logged, or stored. Recording happens only after the typed gate (`I SUBMITTED`); the approval is consumed exactly once, and a changed profile after approval requires a fresh review.
4. **Verify** — `zwip verify <task-id> --evidence <path> --confirm` with an artifact under gitignored `captures/evidence/`.

## Required data

Contact email (used at opt-out and for the verification email) and at least one listing URL. Name/city/state are optional and used only for discovery guidance text.

## Verification method

Self-verifiable via public re-search: after Spokeo's processing window (about 72 hours), search for the listing URL again. **"verified_removed" means exactly this: the listing URL no longer shows the profile on re-check — nothing more.** Required evidence: a screenshot of the empty re-search result taken after 72 hours, saved under `captures/evidence/`. A screenshot of the confirmation email is supporting evidence only — **it is not sufficient on its own**, because the email proves the request was confirmed, not that the listing is gone.

## Live rehearsal runbook (first real broker, owner-executed)

Nothing here has been tested against the live site yet. This runbook is the plan for the first end-to-end rehearsal; update it with what actually happens.

**Day 0 — discover, submit, confirm by email**
1. Discovery: in your own browser, search spokeo.com for your name variants (and city/state); copy each matching listing URL into gitignored `captures/profile.local.json` (see the synthetic example at `tests/fixtures/spokeo/owner_profile.example.json`). Never commit a real profile.
2. Create/review the task: `zwip submit-spokeo --profile captures/profile.local.json` (task ID optional — omitting it creates a new task in `discovered`).
3. Walk the packet in the terminal: *Find your listings* → *Opt out of each listing* (one opt-out form per listing at https://www.spokeo.com/optout, CAPTCHA solved by you) → *Confirm by email* (click each listing's confirmation link; check spam/junk).
4. If a confirmation email has not arrived, interrupt (Ctrl-C) and re-run the same command later. The approval was recorded before the walkthrough and stays valid; the packet fingerprint check will refuse a changed profile, so do not edit the profile between runs.
5. Only after every listing's link is clicked, type `I SUBMITTED` at the gate. The task moves to `awaiting_confirmation`. Do not verify yet.

**Day 3+ — re-search and verify (after ~72 hours)**
6. Re-search each listing URL in your browser. If a listing still shows the profile, wait longer and re-check; do not mark it verified.
7. Save a screenshot of each empty re-search result under gitignored `captures/evidence/`.
8. `zwip verify <task-id> --evidence captures/evidence/<re-search.png> --confirm` — only now can the task become `verified_removed`.
9. Record the actual outcome (how long the email took, whether the listing was gone at 72 hours, any reappearance) in the task history or the roadmap; do not claim removal without the re-search evidence.

## Failure states

| Condition | Behaviour |
|---|---|
| Empty listing list | Rejected at profile validation; owner told to run discovery first |
| Non-Spokeo or non-https listing URL | Rejected at profile validation |
| Email link never clicked | Request is not processed by Spokeo; task stays `awaiting_confirmation` |
| Confirmation email not yet arrived | Interrupt the walkthrough (Ctrl-C) and re-run the same command later; approval stays recorded, nothing is submitted twice |
| Confirmation email clicked but listing still present after 72h | Wait longer and re-check; do not verify — the email alone is not proof of removal |
| CAPTCHA | Solved by the owner, never by the tool |
| Multiple listings | Each needs its own opt-out request; the packet iterates all of them |
| Reappearance from new data ingestion | Expected over time; re-check quarterly and repeat the flow |
| Changed profile after approval | Fingerprint mismatch; fresh review required |
| Walkthrough interrupted | Task resumes with the same approval; nothing is recorded without the typed gate |
