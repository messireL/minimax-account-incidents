# Terms, refunds and authentication — contextual findings (2026-12-11)

**Scope:** Background evidence for evaluating MiniMax account-access reports. This document **does not** establish a cause, a contract violation, or a link to the November privacy incident. Dates below distinguish effective dates from user-reported incident dates.

## 1. Official terms

- [MiniMax Open Platform Terms of Service](https://platform.minimax.io/protocol/terms-of-service): search-indexed official page displays **Effective Date: December 2, 2026** (checked 2026-12-11). This does **not** prove the terms were substantively changed on that date; a previous archived version and a clause-by-clause comparison are still required.
- [MiniMax Subscription Service Terms](https://code.minimax.io/doc/en/payment-policy.html): the publicly indexed official text provides for revocation of paid benefits, suspension or termination if a bank, card network or payment provider revokes a payment or requires a refund because of a customer's or third party's conduct. **This is a contractual possibility, not evidence that it happened to any reported user.** The date of the current text's introduction has not been independently established.

**Do not infer:** that MiniMax initiated the reported Reddit refund, that fraud checks caused the December restrictions, or that a user breached the terms. The contract governing each customer's actual product, region and purchase period must be determined first.

## 2. Technical HTTP 401 ambiguity

- [MiniMax-AI/minimax-code, TUI changelog](https://github.com/MiniMax-AI/minimax-code/blob/main/packages/tui/CHANGELOG.md): official project records a fix for long-running tasks stopping with a 401 error after repeated sign-in credential renewals.

A 401 response is a symptom and can be caused by credential handling or other reasons. **This changelog fix is not established as the cause of the December 8 account-lockout reports**, nor does it mean those accounts were restored. The exact version/release date of this line needs verification before chronology conclusions.

## 3. Separate subscription-limit discussions

- [LINUX DO — M4 on a 1,190 RMB/year plan, user reports consuming 53% of weekly allowance in 53 minutes](https://linux.do/t/topic/3296409). Public report dated around December 3–4, 2026 (per indexed snippets). Discussion of model quota, **not evidence of an account ban**.
- [LINUX DO — 119 RMB plan, quota discussion](https://linux.do/t/topic/3297223). A different quota discussion; not independently verified benchmarks and not proof of suspension.

## 4. Questions worth investigating

1. Obtain archived versions of relevant terms to identify **actual text changes** versus a new effective date.
2. Determine which conditions govern *MiniMax Open Platform*, *MiniMax Code*, and *Coding Plan* respectively.
3. For each reported refund, document payment, restriction and settlement chronology **using redacted, voluntarily provided evidence**.
4. Separate authentication-client bugs from server-side account restrictions.
5. Seek written confirmation of official suspension and appeal rules, including regional/payment constraints.

**Evidence classification:** Terms/changelog = official texts; forum reports = self-reports; payment-processor hypothesis and a causal relation to the November URL-access/ZDR episode = unverified. No user keys, private account information, or payment records were accessed.
