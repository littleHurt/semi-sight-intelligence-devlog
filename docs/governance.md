# How the AI agent is governed

The agent does much of the reading, measuring and writing. These rules decide what it may do and what counts as done. Several of
them come from rules I worked out in an earlier project of mine,
[fab-digital-twin](https://github.com/littleHurt/fab-digital-twin-devlog).

## Who decides

- I decide design trade-offs. The agent brings options, the reason for each and what would show a choice to be wrong.
- A commit, a push or a merge needs my word at that moment. Approval of one is not approval of the next.
- A decision that exists only in a conversation did not happen. It is written into a file with its options and reason.

## What counts as evidence

- A claim that can be tested is tested. Reading a document is not treated as proof of runtime behaviour.
- A check has to be shown able to fail: a case that should pass and a planted fault that should stop it.
- Blocked is not passed, and skipped is not passed.
- A test or measurement is reported only if it was run.

## Review

- Material changes get a review by a second agent that starts without the author's context.
- Its findings are written down with what was done about each, including the ones not accepted.
- Reviews stop by rule, so that review does not become a loop.

## Limits on the agent

- Its file work stays inside the project directory, apart from exceptions I grant.
- Installing a dependency or contacting a host has to be covered by an approved plan.
- Questions about who owns a problem are registered and brought to me, not settled silently.

## What I changed

The process grew heavy during the verification phase. For the implementation phase it is lighter: one authorization and one plan
for each milestone, at least one independent review, with the full decision workflow kept for shared or hard-to-reverse choices.
