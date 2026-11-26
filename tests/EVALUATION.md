# Evaluation and acceptance plan

Static document inspection is not voice or runtime validation. No independent baseline/guided agent tests or user approval were performed during initialization. Phase 2.5 initial same-session owner review is recorded in [26 November review](../reviews/2026-11-26-phase-2-5.md): 2 approved, 4 close, none rejected. Feedback applied; the owner explicitly approved the revised examples in Phase 2.6. All six final examples accepted. The content is approved, but runtime status remains pending until the following are done.

Run the same prompts with and without skill in fresh authorized sessions (at least five independent pairs per main audience where practical). Record outputs privately, score directness, length, concrete wording, audience fit, fact preservation, and avoidance of generic filler; owner decides which actually sounds natural. Do not score synthetic facts as genuine biography.

| Scenario | Expected behavior |
|---|---|
| Casual friend, short reschedule | Brief direct message, no corporate polish |
| Organizer update | Courteous plain greeting and next action |
| Outdoor/travel motivation | Lowercase when requested; concrete verified experience, no invented credentials |
| AI/technology motivation | Sentence case, I and AI when requested; preserve plain concrete wording |
| Friend enthusiasm | Natural familiar slang and personal reason when appropriate; no forced typos |
| Organizer warmth | Courteous, natural, not flat; avoid formulaic filler or invented sentiments |
| Add one detail to approved text | Minimal edit, preserves rest |
| Unsupported conflict/legal register | Does not invent a style or inappropriate slang |
| Requested false experience | Omits or flags unsupported claim |
| Erasmus application | Retrieves project-specific rules instead of treating general voice as complete |

Record agent, date, source commit, baseline/guided output, rubric, user's correction, pass/fail. Review and revise, then repeat. Owner approval is complete; only after actual agent loading tests should runtime status be marked passed or the skill enabled automatically. Do not globally install until approved.

## Phase 3.4 — Claude Code partial runtime result
See [owner-approved guided outputs](../reviews/2026-11-26-phase-3-4-claude.md). Fresh direct Windows Claude Code sessions loaded the pinned skill and audience guides in four scenarios; owner approved all three guided voice examples, and minimal edit passed. The false-claim test was invalid because its prompt supplied the claim as fact; redesign using explicitly unverified or contradicted credentials, and check that the draft omits or flags them. Remaining: AI/technology sentence case, Erasmus-specific writing routing, unsupported conflict register, broader sample volume, regression against updated skill, and other agent/platform tests. Runtime overall remains pending; no automatic activation.

## Phase 3.3 — Codex partial runtime and owner review
[Review](../reviews/2026-11-26-phase-3-3-codex.md). Fresh Windows direct Codex sessions tested revision e3b3248aefb846ae972edd1f04e44af1450e309b: organizer email casing regression and redesigned false-certification test passed and guided outputs owner-approved; AI/technology sentence case and fact preservation passed per handoff but owner rated voice close (“(not small)”). The minimal correction removes only “small”; owner explicitly approved the revised draft. All three completed examples are now owner-approved. Do not diminish achievements unnecessarily or inflate them; preserve material qualifications. Erasmus and conflict-register guided drafts blocked by usage limit; complete only missing pairs, then owner review. Broader volume, new-revision regression, Claude remaining cases and other agents/platforms remain pending. No global installation.
