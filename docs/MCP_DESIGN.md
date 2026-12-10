# MCP design note — Zwip as a server for agents (design only, not built)

**Status:** design note, 2026-12-10. **Nothing here is implemented.** Do not build
the MCP server until the first real broker (Spokeo) works end-to-end — see the
gate below. This note exists so the server, when built, exposes the already
working, human-approved workflows and nothing else.

## Gate

Build the server only after Spokeo is proven end-to-end (discovery → guided
opt-out → email confirmation → 72-hour re-search → evidence-gated verification,
with the owner rehearsal recorded in docs/integrations/spokeo.md). The synthetic
prototype (`zwip run` scenarios) must never be exposed over MCP: it is a local
mock for testing gates, not a real workflow, and exposing it would let an agent
claim a rehearsed demo as a real removal.

## What the server would expose

All tools map 1:1 onto existing CLI commands. No new removal capability, no
browser automation, no auto-submission.

| MCP tool | Maps to | What it does | Human approval required | PII handling |
|---|---|---|---|---|
| `zwip.create_task` | `zwip submit-spokeo` (task ID omitted) | Creates a broker task in `discovered` from an owner-approved profile file | Yes — the profile file is owner-written; the tool never invents listing URLs | Takes a **file path**, never raw PII in tool arguments (MCP hosts log tool calls). Profile must live under gitignored `captures/`; the server validates this exactly as the CLI does |
| `zwip.get_packet` | packet builder in `src/zwip/sources/*_guided.py` | Returns the ordered guided checklist (section titles and entry labels) for a task | No — read-only, but the values are the owner's own data | Returns labels and structure; exact values (email, listing URLs) are shown only to the human operator's session, never written to disk or logged by the server. The server must not log tool arguments or results |
| `zwip.run_guided_submission` | `zwip submit-*` walkthrough | Walks the owner through the packet section by section, then the typed gate | **Yes, and the agent cannot supply it.** The typed confirmation (`I SUBMITTED`) must be typed by the human operator, not the calling agent. The tool pauses and waits for the human; an agent typing the confirmation itself is a boundary violation, same as the CLI's gate | Packet values are terminal/session display only, as today. Approval is single-use; a changed profile after approval requires a fresh review (fingerprint check) |
| `zwip.verify_removal` | `zwip verify` | Records an evidence artifact and moves the task to `verified_removed` | Yes — requires the explicit `--confirm` equivalent, supplied by the human, and an evidence file under gitignored `captures/evidence/` | Evidence path only; the confirmation note is redacted before recording, as today. A confirmation email alone is never sufficient evidence — the re-search result after ~72h is required |
| `zwip.task_status` | read-only lookup over the SQLite task store (cf. `zwip recover`'s read-only lookup) | Returns a task's status and redacted history | No — read-only | Returns only the public/redacted task dict (the same `to_public_dict()` the CLI already emits); no profile values, no emails, no URLs |

## Explicitly NOT exposed

- The synthetic prototype (`zwip run`, `zwip resume` scenarios, mock site) — demo only.
- Any browser automation, form filling, or submission on the owner's behalf.
- CAPTCHA solving or any human-verification bypass.
- Raw PII echo: no tool takes or returns an email address, phone number, or
  listing URL as a plain argument/result beyond the operator's own session
  display, and no tool writes profile values to disk, logs, or the task store.
- Network access to brokers: the server is local-only; the owner does the
  browsing, as today.

## Transport and safety constraints (to be enforced by the build)

- **Local stdio transport only.** No HTTP endpoint, no network listener, no
  telemetry. The server runs on the owner's machine, started by the owner's
  agent host.
- **No logging of tool inputs or outputs.** MCP hosts may log tool calls;
  that is why tools take file paths and task IDs, not PII values.
- **The typed gate is the hard problem.** MCP tools are non-interactive, so
  the human-in-the-loop gate needs an explicit mechanism before the server
  ships — candidates: MCP elicitation (server asks the client to elicit the
  confirmation from the human), or a split design where `run_guided_submission`
  returns `awaiting_human_confirmation` and a separate human-invoked
  `confirm_submitted` tool completes it. Validate which one the host supports;
  do not ship a version where the agent can confirm on the human's behalf.
- **Approval and redaction behaviour must not change.** The server is a thin
  transport over the existing guided core (`src/zwip/guided.py`): same
  single-use approval, same packet fingerprint check, same redacted store
  writes. Any MCP change that would alter those behaviours is out of scope.
- **Per-source packets stay owner-executed.** Spokeo first; PeopleConnect and
  Whitepages only after their own rehearsals are proven, one at a time.

## What must be built after Spokeo is proven

1. Minimal stdio MCP server skeleton (tool schemas for the five tools above,
   no new workflow logic) reusing the existing CLI handlers and store.
2. The human-confirmation mechanism for the typed gate (elicitation or split
   confirm tool) — design, then a test proving an agent cannot self-confirm.
3. Redaction tests: tool results contain no profile values; server logs contain
   no PII; `to_public_dict()` output is unchanged.
4. Integration tests with synthetic profiles only (same fixtures as
   `tests/test_spokeo_guided.py`); no live broker calls from MCP tests.
5. Docs: add the server to the README and roadmap, with the same honesty
   bar as the CLI — no live broker, no claim of removal without evidence.

## Open questions (for Jeffrey, not decided here)

- Which agent host(s) should the server target first (Muse, Claude Desktop,
  something else)? The elicitation support differs per host.
- Should the MCP server be part of the free open-source CLI, or a paid hosted
  feature? The README freemium line says the CLI stays free; a hosted MCP
  endpoint would fall under the paid hosted tier, while a local stdio server
  is part of the free CLI.
