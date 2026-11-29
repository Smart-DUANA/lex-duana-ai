# Changelog

All notable changes to the Lex Duana plugin are listed here. Versions follow semantic versioning; the version of the manifest, of this file and of the skill archive are always the same.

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
