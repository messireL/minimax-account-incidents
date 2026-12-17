# Project handoff — 2026-12-17

**Repository:** `messireL/minimax-account-incidents` (public); branch `main`.

## Purpose and boundaries

Independent, neutral, public-source record of reports concerning MiniMax account restrictions, authentication failures, refund experiences, support interactions, and official statements. Do not equate public reports with independently established facts. The causes and extent of the December access problems remain unknown; **no causal link** to the November API URL-access/ZDR privacy controversy has been established.

The public repository is for incident documentation, not unrelated organizational correspondence.

## Source of truth

- [README](../README.md): project purpose and reporting policy.
- [Timeline](../TIMELINE.md), [reported incidents](../INCIDENTS.md), [refund reports](../REFUNDS.md), [support status](../SUPPORT_RESPONSES.md).
- [Official statements](../OFFICIAL_STATEMENTS.md), [sources](../SOURCES.md), [open questions](../OPEN_QUESTIONS.md).
- [Community evidence review](COMMUNITY_EVIDENCE.md) with reported December 8–9 incidents and separate historical billing disputes.
- [Terms and authentication notes](TERMS_AND_AUTH_TECHNICAL_NOTES.md).
- [March–December terms comparison](TERMS_COMPARISON_2026-03-30_VS_2026-12-02.md): targeted textual comparison; not a verified exhaustive redline.
- [Issue #1](https://github.com/messireL/minimax-account-incidents/issues/1): public evidence intake.
- [Public Hacker News submission](https://news.ycombinator.com/item?id=50851457): external discussion; engagement not independently verified.
- [V2EX guide](V2EX_PUBLICATION_GUIDE.md): no V2EX topic published as of 2026-12-11.
- [Contribution policy](../CONTRIBUTING.md) and [incident template](../.github/ISSUE_TEMPLATE/incident.yml).
- Language summaries: [Russian](README_RU.md) and [Chinese](README_ZH.md).

## Case status

MiniMax support acknowledged an investigation on December 10, 2026. The account holder reported sending a follow-up in the existing complaint thread on December 11 requesting grounds, relevant terms, service restoration and treatment of prepaid access. **Delivery and any subsequent response have not been independently verified. Personal account restoration has not been confirmed.**

Do not publish private message bodies, registered email addresses, UID/GID, API request identifiers, payment card information, or other identifying details without an explicit privacy review.

## Research and evidence limitations

- Historical terms already contained termination and sanctions provisions; no newly established December rule has been shown to explain December 8 restrictions.
- Subscription terms mention conditional payment-reversal consequences; this does **not** establish the cause of the publicly reported refund.
- A separately documented 401 client-authentication fix does **not** establish the cause of the reported account restrictions.
- User claims about account termination, refunds and consumer complaints are **attributed self-reports** without independent corroboration.

## Release and transfer rules

- Maintain `CHANGELOG.md` and this handoff with each release.
- Initial documentation is marked `v0.1.0`; no GitHub tag/Release is asserted without checking it exists.
- Check link validity and exact event/publication dates.
- Keep claims classified as official statement, self-report, independently corroborated, or hypothesis.
- Preserve the existing repository/documentation structure. Do not use any customer API key or change account settings.
- A removed public file may remain accessible in Git history; do not promise complete historical erasure.


## New evidence — 2026-12-14

The account holder provided a screenshot of a Reddit comment from `Familiar-Ad-2215`. The commenter claims multiple identical email replies from MiniMax, quoting an alleged notice of “suspicious activity” and a temporary suspension with instructions to write `api@minimax.io`. The commenter reports no specific alleged violation or duration. Logged in [COMMUNITY_EVIDENCE.md](COMMUNITY_EVIDENCE.md), [INCIDENTS.md](../INCIDENTS.md), [SUPPORT_RESPONSES.md](../SUPPORT_RESPONSES.md), and [SOURCES.md](../SOURCES.md). This remains **one self-report**, with no independently verified original MiniMax email, exact comment permalink, timestamp, common root cause or outcome. No private screenshot or account identifiers committed.

## December 17 review

The 2026-12-17 review summary reported Reddit updates dated December 14–16: continued loss of paid access, unanswered support emails, a marketing email received while a complaint remained unresolved, and the original poster's reported sharing of the case on X. Direct re-check on December 17 could not retrieve the Reddit thread or X post. These are provisional leads from the earlier review, not independently revalidated findings; exact dates, authors, unique case counts and outcomes require verification. The status history page returned an older cached view without December incident entries, so current official incident counts and absence of an account-related notice cannot be independently confirmed. No new verified recovery, refund or root cause is established by this update.

See [community evidence](COMMUNITY_EVIDENCE.md) and [sources](../SOURCES.md). Do not promote provisional leads to confirmed incidents without source verification. Scheduled monitoring remains paused; manual reviews only unless the maintainer requests otherwise.
