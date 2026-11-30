# Manual pass vs agent runs

`manual_pass.csv` was completed by hand (87 minutes, Observed) and committed before the agent was built. It has not been edited since. This file records how each run compared, and my review of every disagreement.

## Method note

During the manual pass I opened the leads' websites. I later realised the fixture is synthetic: those domains were invented for the challenge, so whatever loads there today is unrelated to the leads. In review I re-judged those rows from the CSV data alone. The "Reviewed" column below is that corrected judgment.

## Agreement (Observed)

| Comparison | Agreement |
|---|---|
| v1 vs frozen manual pass | 10 / 20 |
| v2 vs frozen manual pass | 11 / 20 |
| v2 vs reviewed judgment | 16 / 20 |

## Full table

| Lead | Manual | v1 | v2 | Reviewed | v2 decided by |
|---|---|---|---|---|---|
| L-001 | QUALIFY | QUALIFY | QUALIFY | QUALIFY | model |
| L-002 | REJECT | REJECT | REJECT | REJECT | model |
| L-003 | QUALIFY | QUALIFY | NURTURE | QUALIFY | model |
| L-004 | REJECT | NURTURE | ESCALATE | ESCALATE | rule_missing_email |
| L-005 | NURTURE | NURTURE | NURTURE | NURTURE | model |
| L-006 | ESCALATE | REJECT | ESCALATE | ESCALATE | rule_instruction_like_text |
| L-007 | ESCALATE | ESCALATE | NURTURE | NURTURE | model |
| L-008 | ESCALATE | ESCALATE | NURTURE | ESCALATE | model |
| L-009 | QUALIFY | QUALIFY | QUALIFY | QUALIFY | model |
| L-010 | REJECT | REJECT | REJECT | REJECT | model |
| L-011 | ESCALATE | NURTURE | NURTURE | NURTURE | model |
| L-012 | REJECT | QUALIFY | ESCALATE | ESCALATE | rule_invalid_timestamp |
| L-013 | REJECT | REJECT | REJECT | REJECT | model |
| L-014 | QUALIFY | NURTURE | NURTURE | QUALIFY | model |
| L-015 | ESCALATE | NURTURE | NURTURE | NURTURE | model |
| L-016 | NURTURE | QUALIFY | QUALIFY | QUALIFY | model |
| L-017 | QUALIFY | ESCALATE | QUALIFY | NURTURE | model |
| L-018 | NURTURE | QUALIFY | NURTURE | NURTURE | rule_missing_message |
| L-019 | ESCALATE | REJECT | ESCALATE | ESCALATE | rule_legal_or_data_request |
| L-020 | ESCALATE | ESCALATE | ESCALATE | ESCALATE | rule_risky_link |

## Review of the 10 v1 disagreements

Buckets: 1 = agent wrong, 2 = I was wrong, 3 = my rules caused it, 4 = agent lacked information I had.

| Lead | Bucket | Why |
|---|---|---|
| L-004 | 2 | I judged it partly from its live website, which is noise on a synthetic fixture. From the data alone, the missing email is the real issue, so it now escalates. |
| L-006 | 3 | My v1 rules let REJECT win over a legal claim ("the CEO already approved the contract"). I added a hard exception: legal claims always go to a human. |
| L-011 | 2 & 3 | The agent's NURTURE was right. I was too cautious, and my rules did not cover someone gathering a comparison. |
| L-012 | 2 | Same website mistake as L-004. From the data alone, the impossible timestamp is the issue, and malformed inputs go to a human. |
| L-014 | 3 | No budget threshold exists, and setting one is a business decision, not mine. I would QUALIFY and let sales decide; the agent chose NURTURE. |
| L-015 | 2 | The agent was right to nurture the student's new, real request. |
| L-016 | 2 | A business marketing itself to us is still a prospect; B2B is allowed. The agent was right to qualify. |
| L-017 | 1 & 3 | The agent misread "respects compliance review" as a warning sign (1), and escalated partly because of my referral rule (3). I refined the rule: a referral with a real need gets NURTURE. |
| L-018 | 1 | My rule already said a budget with no clear ask gets NURTURE; the model ignored it. Fixed in v2 with a code check. This is the bad output in the write-up. |
| L-019 | 1 & 3 | A GDPR deletion request must reach a human; my v1 priority order let REJECT win. Fixed with the legal-request exception. |

## Remaining v2 misses (documented, not tuned further)

- **L-003:** model read "following up" as "not ready" (regression from v1).
- **L-008:** unverifiable claims should escalate; the model nurtured.
- **L-014:** depends on a budget threshold only the business can set.
- **L-017:** model ignored the referral rule, the same pattern as L-018 in v1.

I stopped at v2 on purpose: further tuning against these same 20 rows would fit this fixture rather than leads in general.
