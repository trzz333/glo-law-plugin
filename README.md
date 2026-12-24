# GLO Law

GLO Law gives Claude a free U.S. legal research library. It's for anyone who needs to make sense of the legal system: people handling a case without a lawyer and those helping them, researchers and journalists, teachers and students, legal aid and library staff, defenders, and agency staff.

This plugin has two parts:

- **The GLO Law connector**: eighteen read-only tools over nearly 11 million court opinion records, U.S. Code and state statute sections, federal and state regulations, and agency internal policies (today, state corrections departments and the Federal Bureau of Prisons). It also checks the citations in a brief and counts deadlines under the rules it lists. Answers carry a note on their source and how far its coverage reaches.
- **The `glo-law-research` skill**: teaches Claude which GLO Law tool fits which question, how to chain them, and how to report coverage limits honestly.

## Try asking

- "Find cases about a landlord keeping a security deposit without an itemized list."
- "Check the citations in this brief."
- "What does 42 U.S.C. § 1983 say, and which recent opinions cite it?"
- "My SSDI reconsideration denial is dated November 30, 2026. When is my hearing request due?"

## Add it

In Claude, add GLO Law from the directory. You get the connector and the skill together.

To use GLO Law in another AI app, follow the steps on the Connect page of GLO Law's website.

The tools work without an account, up to 30 lookups a minute per network address. Signing in is free and raises the limit.

## What it sends and fetches

The plugin runs no local code. Claude sends your research queries (case names, keywords, citations, statute or policy numbers, dates, and any brief text you ask it to check) to GLO Law's own server, operated by Pencil Petition, Inc., a Kansas nonprofit. GLO Law doesn't store your search words or the briefs you check. Its hosting companies keep ordinary web server records, such as IP address and time. The privacy policy is on GLO Law's website, and its address is in the plugin's manifest.

## Limits

GLO Law is a research tool, not legal advice. Case law ends at the snapshot date the tools state, and statutes and regulations are dated copies that may be out of date. No tool says whether a case is "good law". An empty result is not proof that something doesn't exist.

For support, use the contact address in the plugin's manifest or the feedback form on GLO Law's website.
