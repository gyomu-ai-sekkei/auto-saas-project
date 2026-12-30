# Handoff note: evidence, unknowns and next checks

Use this optional note alongside a Crawl Delta HTML or JSON report to keep the supplied evidence and the next review step together.

[Watch the 16-second illustrated handoff and inspect the exact sample files](https://crawl-delta-lab-20261018.takahiro0328k.chatgpt.site/assets/crawl-delta-report-first). The video uses fictional CSVs and actual comparison-core findings; it is not a screen recording or a customer result.

The note is manual. It does not run checks, verify a live fix, approve a release or prove that a report was delivered.

## Blank note for a private review

Put this block in your own working document. Keep real project URLs, report labels, file references and assignees private. **Do not paste a completed note or client files into the public feedback form.** Leave unavailable information as unknown rather than zero or complete.

```text
Review label / date: [fill in privately]
Earlier export reference and date: [local reference / unknown]
Later export reference and date: [local reference / unknown]
Comparable crawl scope and settings: [checked / differs / unknown]
Basis for that scope assessment: [what was checked / not checked]

Evidence bundle: [local HTML/JSON report reference]
URLs before / after: [counts / unknown]
Change records: [count / unknown; not unique pages]
Evaluation coverage and missing fields: [report coverage / unknown]

Observation needing a decision: [supplied-export evidence]
What that observation does not establish: [boundary]
Next evidence to check: [specific check / undecided]
Next reviewer or assignee: [fill in privately / unassigned]
Follow-up status: [not checked / checked with evidence / unknown]
Evidence for a completed follow-up: [local reference / none yet]

Sharing decision: [share with stated caveats / hold for a check / not reviewed]
Reason and unresolved observations: [write explicitly]
```

## Keep row identity and preparation decisions explicit

For general CSV work, choosing a row key, handling duplicates and preparing the deliverable can remain separate manual steps. Add this block to your private note before accepting a comparison:

```text
Row key field(s) and matching rule: [documented rule / unknown]
Duplicate keys or incomplete rows: [checked with evidence / not checked]
Preparation or normalization applied: [none / private record / unknown]
Required deliverable and remaining step: [format and next task / unknown]
```

For Crawl Delta, the existing [input requirements](README.md#bring-your-own-exports) use `Address` as the row identity: URLs match exactly after surrounding whitespace is stripped, and duplicate URLs or malformed rows are rejected. Do not lowercase URLs, merge duplicates or discard incomplete rows merely to make two reports agree. If a different key or preparation rule is needed, keep that as a separate, explicit step; it is not an added comparator feature.

These are manual note fields, not a validator, a reproduced third-party bug fix or proof of native-export compatibility. Keep source rows, preparation records and completed notes private. Use the [existing public workflow form](https://github.com/gyomu-ai-sekkei/auto-saas-project/issues/new?template=crawl-delta-workflow.yml) only for the general repeated step, frequency, workaround and remaining outcome; GitHub sign-in is required.

## Filled context: the existing fictional example

This section uses the repository's [before CSV](examples/before.csv), [after CSV](examples/after.csv) and actual generated [JSON report](examples/sample-report.json). [Inspect the rendered HTML](https://crawl-delta-lab-20261018.takahiro0328k.chatgpt.site/examples/sample-report.html).

| Note field | Supplied example evidence |
| --- | --- |
| Input kind | Fictional CSV fixture; not an untouched native crawler export |
| Real crawl scope/settings | Not evaluated; the fixture does not establish a production crawl configuration |
| URLs before / after | 3 / 3 |
| Change records | 5: two `resolved_rule`, one `status_changed`, one `added_to_export`, one `absent_from_export` |
| HTTP-status coverage | 3/3 before and 3/3 after |
| Title / description coverage | Each 2/3 before and 3/3 after |
| Follow-up assignee | Unassigned in this fictional exercise |
| Review decision | Share the supplied evidence with its caveats; withhold a site-wide all-clear |

The two rule-now-clear records concern the supplied title and HTTP-error checks. They do not certify a release, a live fix or a ranking outcome. The `/about` URL has both a rule-now-clear record and a status-change record. Five records do not mean five distinct pages.

### Keep the remaining checks explicit

| Supplied observation | Next evidence to check | Handoff status |
| --- | --- | --- |
| `/new` appears only in the later export and its addition record includes a missing description | Confirm comparable crawl coverage, then check whether the blank description is intended in the relevant page context | Needs reviewer check |
| `/old` is absent from the later export | Check crawl scope/settings and the intended URL treatment; absence in a file is not proof of live deletion | Needs reviewer check |
| Metadata coverage differs between exports | Keep the evaluated-row counts with the report; an unevaluated row is not an issue proved clear | Context retained |

There is no separate `new_issue` record for the added page's missing description in this fixture. [Read the five-record walkthrough](WORKFLOW.md) instead of treating the note as another analysis result.

A later status of 0/unknown needs a different conclusion: retain the earlier check as **Cannot re-evaluate**, not fixed. See the [separate one-URL unknown-status example](https://crawl-delta-lab-20261018.takahiro0328k.chatgpt.site/assets/crawl-delta-unknown-status.html); do not merge its three records with this fixture's five.

## Manual redirect review after a status change

A supplied final status of 200 can still differ from a declared destination or coexist with conflicting mapping entries. [Inspect three fictional manual-review cases and download the blank private note](https://crawl-delta-lab-20261018.takahiro0328k.chatgpt.site/assets/crawl-delta-redirect-review).

The saved examples were evaluated on November 14, 2026 and published on November 23. They are separate normalized fixtures, not untouched native exports, new comparison-core results, live checks or customer outcomes. Automated redirect-target checking is not a feature of the browser comparator. Keep real mappings and completed notes private; describe general recurring work only in the public form below.

## Reuse live-check evidence before adding another collector

If your existing workflow uses a live-link checker, reuse its evidence for the next review step. For example, [lychee's published v0.24.2 documentation](https://github.com/lycheeverse/lychee/blob/lychee-v0.24.2/README.md) describes JSON output and redirect handling; lychee is available under MIT or Apache-2.0. Software availability does not establish zero infrastructure or operating cost.

The version's [JSON formatter example](https://github.com/lycheeverse/lychee/blob/lychee-v0.24.2/lychee-bin/src/formatters/stats/json.rs) includes a `redirect_map`, with an `origin` and ordered `redirects` containing each hop's `url` and `code`. This is an example in the published source, not a live check performed for this guide.

| Remaining task | Evidence to retain |
| --- | --- |
| Collect the live HTTP result and redirect path | Original requested URL, observed status/path, checker version, options, check date and any failed or missing checks |
| Decide whether the destination is intended | A separately approved expected destination, the observed destination, and an explicit comparison rule/verdict |
| Compare two saved crawl exports | Comparable before/after CSVs and the existing Crawl Delta HTML/JSON report; retain its unevaluated fields |

In the reviewed [client implementation](https://github.com/lycheeverse/lychee/blob/lychee-v0.24.2/lychee-lib/src/client.rs), `--remap` changes the URI **before** it is checked. It does not establish that the original URL redirects to that replacement. `--max-redirects` limits following redirects; it does not supply your intended destination. Preserve the original request and any remap configuration so these cannot be confused.

Keep the approved mapping and completed review private. A successful HTTP status or a recorded redirect chain does not establish business intent. If destination evidence is missing, leave the verdict unknown; do not infer a successful target match.

A lychee JSON report is separate live-check evidence, not a before/after CSV input for Crawl Delta. Renaming it to `.csv` does not convert it. No lychee-to-Crawl Delta adapter or end-to-end native-export compatibility is established here.

Source review: December 17, 2026, pinned to v0.24.2. No installation, live network check or end-to-end CLI run was performed for this note. The existing manual note and browser comparator gain no new automated checking feature.

## Keep HTTP-only and browser-navigation evidence separate

[Google Search's redirect guidance](https://developers.google.com/search/docs/crawling-indexing/301-redirects) distinguishes HTTP redirects from JavaScript location redirects, which need rendering, and notes that rendering may fail. An HTTP-only redirect path is not proof of browser navigation or Google processing.

If an acceptance check depends on browser navigation, keep that as a separate required check. [Chrome's Network reference](https://developer.chrome.com/docs/devtools/network/reference#preserve-log) documents **Preserve log** to retain requests across page loads. Record the destination actually observed in an existing authorized browser when that check is needed; this guide does not perform it.

Add these fields to your own private note:

```text
Evidence mode: [HTTP-only / browser observation / unknown]
Tool/version, settings and check date: [private reference / unknown]
Observed HTTP path: [private reference / not checked]
Browser-observed destination: [private reference / not checked]
Expected destination and comparison rule: [approved private reference / unknown]
Required checks still missing: [list / unknown]
Verdict: [checked with evidence / not checked / unknown]
```

Chrome documents a [sanitized HAR export](https://developer.chrome.com/docs/devtools/network/reference#save-as-har) that omits selected sensitive headers. Do not treat that label as permission to share a capture: keep project URLs, captures and completed notes in your approved private workspace, and never put HAR files or client data into the public workflow form. No HAR upload or browser check is required to read this guide or use the offline comparator.

Documentation review: December 21, 2026. This is a manual checklist, not a browser test or customer outcome. It does not establish Google rendering/indexing or an intended-target match, and adds no automated feature.

## What still needs manual work?

If the note leaves a recurring task unresolved, [describe the general workflow, current workaround and missing outcome](https://github.com/gyomu-ai-sekkei/auto-saas-project/issues/new?template=crawl-delta-workflow.yml). Say whether you used your own CSVs or only read an example, and how often the task repeats. It is fine to say the free tool is sufficient.

Posting requires GitHub sign-in and creates a public issue. Do not include completed notes, CSVs, client URLs, personal/client information, credentials or private screenshots. Reading this note and [trying the browser tool](https://crawl-delta-lab-20261018.takahiro0328k.chatgpt.site/#workspace) require no account. A self-report is not independently verified use, time saved or a purchase. No private support, response time or future feature is promised.
