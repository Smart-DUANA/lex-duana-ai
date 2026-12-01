# Changelog

All notable changes to the Lex Duana plugin are listed here. Versions follow semantic versioning; the version of the manifest, of this file and of the skill archive are always the same.

## 1.3.0

- Amended texts: reading tools serve the version in force (published amending acts applied), with the list of acts applied.
- New optional `as_of` (YYYY-MM-DD) on `lex_get_article`, `lex_get_node` and `lex_get_articles_by_numbers`: the text as it stood on that date, clearly labelled, never presented as the text in force.
- New tool `lex_get_article_history`: the published base text, then the wording after each amending act, with its official reference, dates, public explanatory note and excerpt.
- New tool `lex_list_amendments`: the published amending acts of a document.

## 1.2.0

- Daily limits multiplied by five: Free 500 tool calls per day, Pro 10000.
- New tool `lex_usage`, not counted: plan, daily limit, calls used and remaining, reset time.
- Every tool result now carries a `usage` block; on the Free plan the skill tells the user when half, then one fifth of the day's quota is left, and when it is used up, and that Lex Duana Pro raises the limit.

## 1.1.0

- The connector, the guides and the privacy policy now use the `lexduana.com` domain.

## 1.0.0

- First public version.
- Connector to the Lex Duana server (`.mcp.json`, server name `lex-duana`), with sign-in by Lex Duana account.
- Skill `lex-duana`: when to use the `lex_*` tools, how to cite a text and its version, how to keep the number of calls low, with five reference files loaded on demand.
