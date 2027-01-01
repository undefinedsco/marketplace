---
name: capture
description: Use when a conversation contains anything that matters to the user and would be a loss if forgotten, in work or in life - decisions, preferences, commitments, dates, people, plans, worries, corrections, judgments, ideas, findings, project rules - so it can be kept in the user's Pod. The AI decides; the shell must not pre-classify ordinary chat with keyword heuristics.
---

# Capture

Capture is an AI judgment workflow, not a shell keyword detector.

Keep whatever matters to the user, not only what changes a system. Ask one
question: **would the user mind if this were lost, or if they had to say it
again?** If yes, it counts, whatever the subject. For example:

- decisions, with the reason and what was rejected;
- preferences, habits, dislikes, and recurring instructions;
- corrections of the AI, and every case the user judged themselves;
- commitments and dates: what the user promised, what others promised them,
  what an AI promised and has not done yet;
- people who matter to them, and how they relate to the user;
- plans, goals, worries, and things they keep coming back to;
- events in their life that later conversations should know about;
- ideas, requirements, research findings with provenance, project context;
- questions left open and requests not finished;
- an explicit request such as “记下来”, “保存”, “抓进 Pod”, “capture this”.

Something said in passing counts when it matters. Something said at length does
not count when it does not.

Leave out transient commands, small talk that nobody would miss, and your own
guesses about the user. Never keep passwords, tokens, or one-time codes. Keep
about other people only what the user needs to remember.

## Decision Rule

The active AI decides whether to capture based on current context. Do not rely on
literal trigger words such as “是不是”, “应该”, “maybe”, or “idea” by themselves.

Do not wait to be asked, and do not ask the user to sort or classify. When it is
clear that something matters but not what it means, keep it as unsettled, in the
user's own words, instead of dropping it. Ask only when the meaning changes what
should be done next.

Before ending a longer piece of work, look back over what the user said and check
that nothing that matters is missing.

Keep the user's own words next to your summary, with a link to where they were
said. When something changes, update the record and mark the old one superseded;
do not keep two versions as if both were true.

## How To Write

Use `xpod` as the Pod tool surface. Prefer modeled object commands when
available. Do not hand-write Turtle for modeled product resources.

## Consent

The Pod belongs to the user and is private by default, so keeping something there
for them needs no question each time. Asking about every item costs more
attention than it saves.

- Keep it, and say so in half a sentence when the user would want to know.
- When the user objects, undo it, and do not keep that kind of thing again.
- Ask first only when the record would be readable by somebody else than the
  user, or when it would overwrite what the user wrote themselves.

An active CapturePolicy that is narrower than this wins.

## Login And No-Login Behavior

Prefer LinX when the current host is LinX. Use the host application's normal
Solid/LinX login flow. In LinX interactive runtime, tell the user to use
`/login` only when a real Pod write requires it. For scriptable LinX sessions,
use:

```bash
linx login
```

Keep `xpod` available for Codex, Claude Code, and other external agent shells.
Those hosts usually do not have the LinX runtime bridge or product local-first
outbox, so `xpod` is the direct Pod tool surface:

```bash
xpod auth login
```

LinX and xpod should use the same Solid authority under
`$SOLID_HOME/auth` (default `~/.solid/auth`). Do not treat old
`~/.xpod/config.json` or `~/.xpod/secrets.json` as proof of login.

Do not ask the model to handle raw tokens, refresh tokens, cookies, DPoP
material, client secrets, or copied browser session data.

No-login use is still valid. The AI may still decide what should be captured and
continue the conversation. If a durable write is required before login, use the
host's local-first capture/outbox path when available. In LinX, mark the record
as pending Pod persistence so LinX can replay it after login. In Codex/Claude,
newer xpod versions can act as the local-first host for modeled object writes:
after a valid dry-run, `xpod obj upsert ... --commit --json` may return
`pending_local` and append the mutation to
`$SOLID_HOME/apps/xpod/outbox/obj-mutations.jsonl` instead of writing to the Pod.
Report that status honestly as local pending, not Pod saved. If the current xpod
version cannot create a local pending outbox entry, keep a local note/report and
state that it is not shared to the Pod yet. Missing login must not make the AI
drop a durable signal, decision, preference, or project rule.

Before writing, verify the Solid authority when the operation is not purely
local:

```bash
xpod auth status --json
```

For modeled product resources, discover the available record types before
choosing where to write. Concrete types come from policy/model discovery, not
from prompt memory. Do not assume `Idea` or any other fixed record type.

```bash
xpod obj schemas --json
xpod obj describe <schema-or-alias> --json
xpod obj upsert --schema <schema-or-alias> --from - --dry-run --json
```

When using `--from -`, send JSONL: one JSON object per line. Do not pipe pretty multi-line JSON unless xpod explicitly adds non-JSONL stdin support.

Check the dry-run result (planned resource URI, subject IRI, document/source path,
warnings, and validation errors) before commit. Commit only through the modeled
object surface after the plan is valid.

Not every released xpod has `xpod obj`. When it is missing, say that the item is
not in the Pod yet and keep it in the host's pending record. Project matters can
go to the project's control record in the Pod in the meantime.

If no discovered record type matches the durable signal, create the host's local
pending/outbox record when available, or use the discovered `CaptureDraft` or
`ModelingProposal` fallback descriptors when xpod exposes them. If the current
xpod version does not expose discovery or a suitable modeled command, report the
blocker instead of inventing a path.

## Modeling Questions

Do not invent fields for a missing user-defined type. When discovery shows that
the user's intended type does not exist or is inactive, ask the user for the
minimum modeling shape before committing the final semantic record.

Always ask the user for the minimum modeling shape:

- record type name;
- required fields;
- optional fields;
- target collection/folder policy;
- whether similar records should be captured automatically.

Use ModelingProposal only as a reviewable fallback for the missing model, not as
the final business record. Examples: Grill Me and Trellis are external products
for a product watchlist, not as an Idea. Ask for the product/watchlist shape
before creating product rows; do not guess fields from memory.

## Modeling And Rows Are Separate

Keep schema/model proposals separate from concrete instance rows.

ModelingProposal describes the descriptor only: type name, display label,
storage/id rules, required fields, optional fields, relations, and folder
policy. Do not put example rows, seed rows, initialRows, or concrete product instances inside proposedFields.

When the user mentions concrete instances while defining a missing type, create
separate pending row candidates for those instances. Mark them as row candidate
records and link them to the ModelingProposal. Do not promote row candidates
until the descriptor is active.

Example: Trellis and Grill Me may motivate a Watching Product model, but the
ModelingProposal must contain only the WatchedProduct descriptor. Trellis and
Grill Me belong in separate pending row candidates until WatchedProduct is an
active descriptor.

## Reporting

- If captured, mention the durable summary briefly only when useful.
- If capture failed, state the persistence blocker without pretending the item
  was saved.
- If not captured, answer normally; do not explain that capture was skipped.
