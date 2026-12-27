# DSH subagent orchestration

DSH 0.4.0-rc.1 removed the `workflow` tool (and `ralph`), so this skill's
fan-outs use the DSH `subagent` tool. Each subagent runs in its own context,
receives only the prompt you pass, and does not see this conversation. Its
completion notice carries its final assistant output; there is no
`outputSchema` and no structured result object.

The dispatcher keeps its own context small: pass paths, never transcript
content. DSH reports this skill's base directory in `<skill_resources>` when
the skill loads. Pass that absolute base directory in every prompt so the
subagent can read `prompts/…` and `references/…` without guessing.

## Dispatch pattern

1. Compose one standalone prompt per item. Every prompt names the skill base
   directory, the absolute case file path, and the item's prompt file.
2. Issue the independent `subagent` calls together in one assistant message
   (they run in background by default). Give each a short `name`, e.g.
   `analyst-skill-timeline`.
3. Keep working locally (ledger, reading reports that have finished). Results
   arrive as completion notices. When you are genuinely idle, wait in
   bounded stretches with `wait_agent`; reconcile live children with
   `list_agents` (`{ running, limit, agents }`). Do not poll with short
   timeouts.
4. Read each result. Discard any finding without a `path:line` citation. A
   failed or silent subagent is not "no findings": re-run it.
5. Write the returned findings to `findings/<dimension>.md` yourself; the
   subagents do not write them.

## Analyst fan-out (step 3)

Prompt template (substitute the parts in `<>`):

> Read `<base>/prompts/analyst-common.md` first, then
> `<base>/prompts/<dimension>.md`.
> CASE: `<absolute case file>`
> RANGE: `<optional turn or line range>`
> Return the findings in the format analyst-common.md gives. Every finding
> must cite `path:line`.

Dispatch one analyst per dimension (`skill-timeline`, `plan-adherence`,
`repeated-work`, `stumbles`, `quality-evidence`, `request-conflicts`,
`cost-and-time`). Split a dimension by turn range when the transcript is
long: name the range in `RANGE` and dispatch again for the other range.

## Scrub and audit loop (step 6)

Dispatch `prompts/scrub.md` as a subagent, then `prompts/scrub-audit.md` as
another subagent, supplying BUNDLE, PUBLIC_REPOS and PROPRIETARY in each
prompt. Repeat both until the audit's final output starts with CLEAN or the
round cap (four) is reached. The audit returns MISSED with `file:line`
categories to fix; the scrubber returns the rewritten file list and the
scrub-log path. The log stays in `BUNDLE/scrub-log.md`. A round cap reached
without CLEAN is reported as "audit did not reach CLEAN in N rounds", never
as clean.

## Similar-session matchers (step 7)

Dispatch one subagent per candidate with `prompts/similar-session.md`, the
case file, the candidate path, and the signature, in parallel. Collect the
marker results into report §9.
