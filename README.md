# GLO Law

GLO Law gives Claude a free U.S. legal research library. It's for anyone who needs to make sense of the legal system: people handling a case without a lawyer and those helping them, researchers and journalists, teachers and students, legal aid and library staff, defenders, and agency staff.

This plugin has two parts:

- **The GLO Law connector** (`https://mcp.glolaw.org/mcp`): eighteen read-only tools over nearly 11 million court opinion records, U.S. Code and state statute sections, federal and state regulations, and agency internal policies (today, state corrections departments and the Federal Bureau of Prisons). It also checks the citations in a brief and counts deadlines under the rules it lists. Answers carry a note on their source and how far its coverage reaches.
- **The `glo-law-research` skill**: teaches Claude which GLO Law tool fits which question, how to chain them, and how to report coverage limits honestly.

## Try asking

- "Find cases about a landlord keeping a security deposit without an itemized list."
- "Check the citations in this brief."
- "What does 42 U.S.C. § 1983 say, and which recent opinions cite it?"
- "My SSDI reconsideration denial is dated November 30, 2026. When is my hearing request due?"

## Install

In Claude, add GLO Law from the directory. The plugin listing installs the connector and the skill together.

Gemini CLI: `gemini extensions install https://github.com/trzz333/glo-law-plugin` (adds the connector and loads the research skill as context).

Any other MCP client: add a remote server at `https://mcp.glolaw.org/mcp` (Streamable HTTP). Step-by-step instructions for ChatGPT, Grok, Le Chat and Perplexity are at https://glolaw.org/case-search/connect

The tools work without an account, up to 30 lookups a minute per network address. Signing in is free and raises the limit.

## What it sends and fetches

The plugin runs no local code. Claude sends your research queries (case names, keywords, citations, statute or policy numbers, dates, and any brief text you ask it to check) to `mcp.glolaw.org`, operated by Pencil Petition, Inc., a Kansas nonprofit. GLO Law doesn't store your search words or the briefs you check. Its hosting companies keep ordinary web server records, such as IP address and time. Privacy policy: https://glolaw.org/privacy

## Limits

GLO Law is a research tool, not legal advice. Case law ends at the snapshot date the tools state, and statutes and regulations are dated copies that may be out of date. No tool says whether a case is "good law". An empty result is not proof that something doesn't exist.

Support: info@glolaw.org
