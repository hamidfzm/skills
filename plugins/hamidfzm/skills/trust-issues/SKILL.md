---
name: trust-issues
description: Proof of done. Use when starting any build, fix, report or automation task that will end in a done claim; when reviewing work an agent produced; when a mistake repeats; or before a send, delete, payment or publish.
---

# Trust issues

Take nothing on its say-so, your own work included. Every claim of done carries a **receipt**: evidence the user can check without taking your word for it. No receipt, not done. Budget for it: checking the work can cost more than building it.

## 1. Name the receipt first

Before building, write one line: the receipt that will prove this works. Pick it from what the user would look at, not from what is easy to produce.

| Work | Receipt |
|---|---|
| Code change | the real run: the command and its output, or the request and its response |
| Bug fix | the reproduction, red before the fix and green after |
| UI | screenshots of the flow driven as a user, covering every feature the change touches |
| Report or analysis | every number traced to its source cell, row or query |
| Slides or document | every page opened and looked at |
| Script or automation | one real example run end to end |
| Server or config | the live check (curl, dig, systemctl, the dashboard), not the config file |
| Anything else | a fresh session lists every claim with no backing; each one is backed or cut |

## 2. Use it like its user

Passing tests and type checks prove the code agrees with itself; they are not a receipt. Drive the thing the way its user will: run the app, click through the flow, call the endpoint, open the output file. If the project keeps a feature map (the features as a user sees them), walk every entry the change touches. If it has none and the change is user-facing, offer to start one.

## 3. A fresh reader grades it

The builder never grades its own work. For anything past a one-line change, hand the result to a reader who did not watch it being built: a subagent or a separate session at minimum, on a different model when one is wanted. Brief it with the artifact (diff, file, link) and the receipt from step 1, and ask what is wrong or unproven. Keep your conclusion and your hypothesis out of the brief, so the reader stays unanchored. Fix what it finds, then produce the receipt again.

## 4. Stop at one-way doors

Two-way doors (local edits, branches, drafts, anything undone in one step) go ahead. One-way doors wait for the user's explicit yes: sending (email, chat, PR or issue comments), deleting anything this task did not create, paying, publishing (release, tag, package upload, public post), pushing, force-pushing or merging to a shared branch, deploying, migrating or dropping data, changing access, DNS or firewall rules on a live machine, and anything else that cannot be undone in one step. At the door, show exactly what will happen and the receipt, then wait. A request that already names that exact action is the yes, for that action only, once. A one-way action that keeps coming up gets blocked by a deny rule or a hook.

## 5. Report with the receipt

The done message leads with the receipt (the command and its output, the screenshot path, the link, the traced sources), then names what was not verified. A claim with no receipt beside it is worded as unverified.

## When a mistake repeats

The second time the same mistake happens, it becomes a check the machine enforces: a test that fails if it comes back, a type, a lint rule, an assert, a hook. A rule written only in a prompt or an instructions file (CLAUDE.md, AGENTS.md) is the weakest fix; reach for it only when no check can express the rule. Example: a checkout test proving a discount changes the final amount.

## Code that needs no comment

Default to no comments: the names and the structure carry the meaning. A comment that explains a workaround (a sleep, a retry loop, a magic number, a swallowed error) is a hack with an excuse attached, so fix the cause instead. When a limit is real and stays, pin it with a check from the section above; a one-line note naming the limit (such as a `shortcut:` comment) may sit beside that check, never in place of it.
