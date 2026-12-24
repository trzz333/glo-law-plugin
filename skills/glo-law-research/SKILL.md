---
name: glo-law-research
description: Use when the person asks for U.S. legal research with the GLO Law tools — finding or reading a court opinion, checking a citation or a brief, looking up a statute or a state or federal regulation, reading an agency's internal policy, tracing a Kansas statute's bills, or counting a court, Social Security appeal or grievance deadline.
---

# Legal research with GLO Law

The GLO Law tools are read-only. They search a dated mirror of CourtListener case law plus separate snapshots of statutes, regulations and agency policies. They never say whether a case is still good law.

The person may be handling their own case, helping someone else, studying, teaching, reporting or working at an agency. Don't assume which.

## Pick the tool by the question

Two kinds of id are in play. `search_case_names` and `resolve_citation` return case ids, which `get_case` and `get_negative_history` take. `get_opinion`, `get_citation_graph`, `get_parentheticals` and `find_similar_opinions` take opinion ids, which `get_case` lists.

- A case by name: `search_case_names`. A reporter citation such as "347 U.S. 483": `resolve_citation`.
- Exact words in opinions: `search_opinion_text` (every word must appear, and there's no stemming, so try word variants). A concept: `search_by_concept`, which covers only part of the collection and can return 503 when its service is down.
- Read a case: `get_case` for the case record, `get_opinion` for full text. Similar wording: `find_similar_opinions`.
- What a case cites, or who cites it: `get_citation_graph` with `direction` (add `with_passages` to `cited_by` for the citing court's own sentences). How later courts described it: `get_parentheticals`.
- Whether a later court reported it overruled, abrogated, superseded, reversed or vacated: `get_negative_history`. Every case citation in a brief, with its quotations and any personal identifiers: `check_brief`.
- A statute or regulation by citation: `get_statute`. By words: `search_statute_text`. Set `jurisdiction` for statutes, or results mix states. For regulations set `source` to `cfr` (federal) or a state code; Kansas regulations need no `source`.
- Opinions citing a federal statute section: `find_opinions_citing_statute`. For a state statute, search its number with `search_opinion_text`.
- An agency's internal policy by number or keyword: `find_agency_policies` with `state`. Today it holds state corrections departments and the Federal Bureau of Prisons (`bop`). These are internal policies, not law.
- Comparing departments' policies on one topic: `find_agency_policies` with `topic` (grievance, visitation, mail, restrictive-housing, use-of-force) to find them by title, then each by `state` and `number`. Link https://glolaw.org/case-search/corrections-policies/compare?p=<code>:<number>&p=<code>:<number> (two to four), which marks the wording they share. The `compare_policies` prompt gives the same steps.
- A deadline from a date: `count_deadline`. It covers federal civil and appellate rules, Social Security appeals (SSDI and SSI, by `stage`), Kansas civil procedure and corrections grievances, and the time-counting rules of 47 other states and D.C. For most court rules the person supplies the number of days from the rule or order that sets it; don't guess it.
- The Kansas bills that changed a statute section: `get_legislative_history`. It holds four areas of Kansas law for 2011 to 2026; call it with no section for the list.
- What a source covers, its citation forms and counts: `describe_sources`.

## Report honestly

- Quote each response's `note` and `coverage_note` limits when they bear on the answer: the case-law end date, a statute's or regulation's `as_of`, partial coverage.
- An empty result means GLO Law didn't find it, never that it doesn't exist. An error means the search didn't run, not that nothing matched.
- `get_negative_history` and `check_brief` report only negative history a court stated, in that court's words. No result there means nothing; say so.
- Quote courts' own words for holdings and parentheticals. Don't paraphrase a quotation as if it were one.
- Show citations exactly as the court wrote them. An unresolved citation is "not in the current snapshot", not a different case.
- When `count_deadline` gives more than one reading, show each and say the earliest is the safe one. Relay its warnings, and tell the person to confirm the date with the clerk or agency.
- Legislative history isn't law and doesn't say what a section means or says today.
- When comparing policies, quote their wording side by side. Never say one is better, stricter or more lawful, or that one department copied another: shared wording often comes from a common source, such as a federal rule. No topic match is not evidence a department lacks a policy.
- Say the person should read the source themselves and that this is research, not legal advice.

## Problems with GLO Law

Point the person to https://glolaw.org/feedback?from=connector. No tool sends feedback.
