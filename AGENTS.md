# Codex / AI Agent Instructions

## Scope
These are repository-wide instructions for work on this trading-analysis project. They do not grant trading authority. Do not place account data, personal schedules, private Google Sheets URLs, credentials, or personal investment positions in this public repository.

## Analysis entrypoint
When working on the stock-analysis workflow, first locate the *authorized* current analysis template and operating policy in the user's connected private project files or Google Sheets, if the environment has access. Do **not** assume that Codex or this GitHub repository has access to ChatGPT project attachments or private Sheets. If unavailable, report them as unavailable rather than invent contents.

At run time:
1. Read the latest applicable official analysis template and its version.
2. Read the current user operating rules and practical monitoring constraints from the authorized data source.
3. Check the most recent analysis, frozen forecasts, forecast-vs-actual reviews, and lessons.
4. Verify the available quotation/chart timestamp and whether it is an intraday or final bar.
5. Verify position and open-order status from a current, authorized source; do not infer it from a past analysis.
6. Produce structured analysis, executable/conditional order candidates, forecast paths, independent counter-hypotheses, and next actions.
7. Keep price direction, path, timing, support/invalidation, possible fills, actual fills, hypothetical P&L, and real P&L separate.

## Execution and risk control
- Always respect the current user-provided maximum position and risk limits from the **private** policy.
- Do not design a workflow that assumes continuous manual monitoring unless explicitly authorized.
- Compare limit orders, stop entries, and waiting; evaluate expected reward-to-risk against the first obstacle.
- Ensure multiple pending entry orders cannot exceed the authorized combined position.
- Conditional exchange/broker orders must only be described as executable when the actual supported order type and linked exit behavior are verified.
- Never place or cancel live orders without explicit authorization and appropriate broker integration.
- Forecasts must be immutable once recorded; later observations and scores go to separate records.
- Never call synthetic, hypothetical, or backtested fills actual trades.

## Project safety
- Review the existing repository instructions and tests before code changes.
- Keep live order execution disabled by default; fail closed on missing data, stale state, or order verification failure.
- Avoid committing private data to the public repository.
