---
name: nuke-tests
description: Audit a test suite, and cut the tests that don't earn their place.
disable-model-invocation: true
argument-hint: "Paths to audit, or nothing for the whole suite"
---

## Requirements

- Skill `tdd`: install from [mattpocock/skills](https://github.com/mattpocock/skills).
- A clean `git status`: commit your work first. Reviewers break and restore code, which would lose uncommitted edits.
- A green test suite: fix or skip the failing tests first. A break proves nothing in a suite that's already red.

A skill counts as installed if it's in your list of available skills, a skill folder (the project's or the user's), or an installed plugin's folder. Look in all three before calling one missing: the list can leave some out, and plugins live outside the skill folders. If anything is missing, change nothing and stop: tell the user what's missing and how to fix it.

# Nuke tests

A test costs a run on every PR, and a flaky one costs trust in every red. It earns that cost only by guarding a bug a user would hit, with a break that turns it alone red. This skill audits the suite and cuts the rest.

The scope is the paths the user names, or the whole suite.

## The rubric

[rubric.md](rubric.md) decides every verdict, together with `tdd` and whatever the repo documents about testing. Look for that in its agent instructions, contributing guide, style guide and docs. Where the repo's own rules disagree with the rubric, the repo wins. Every verdict cites the rule that decides it.

## 1. Baseline

- Find out how the repo runs its tests: the command for the suite, for one file, and for listing tests, and its full check (typecheck, lint, tests).
- List every test, and every test file on disk. Explain each file the runner doesn't pick up.
- Run the suite once with a machine-readable reporter if the runner has one. Record each file's time, and the test count of each **group**: a runner project, package or environment.
- If the repo runs tests in more than one environment, such as a browser and plain node, run each test file from an expensive one in the cheapest one that could hold it. Use a temporary copy beside the file, record which tests pass, and delete the copy. A test that passes there may not need the expensive environment; step 3 proves it can still fail there before it moves.
- Write the **protected list**: where this repo does each thing in `rubric.md` § Keep a guard on what can't be lost, with its files and any doc that covers it.

Done when every test file in scope has its time and group, each expensive one has its result in the cheaper environment, each file the runner skips has its reason, and the protected list is written.

## 2. Audit

Batch the files in scope by module. Brief a subagent with [auditor.md](auditor.md) for each batch, twice, with the two passes blind to each other. Where they disagree on a test, a third pass decides it. Give each pass its files, their baseline rows, the protected list, and the paths of `rubric.md`, the `tdd` skill and the repo's testing docs.

Then check the cuts against each other, across all batches. Every Merge target, and every test a Delete names as its cover, must survive: it can't be marked Delete or Merge itself. Where it is, follow the chain to a surviving test that covers the same break and name that one instead. If there is none, as when two tests name each other, turn the cheapest test in the chain back to Keep and point the others at it.

Done when every test in scope has one verdict and its reason, and every cut that names a cover or a target names a surviving test.

## 3. Over-cut review

Every Move, and every Delete and Merge whose row names a bug it pins or an area on the protected list, goes to a reviewer subagent briefed with [reviewer.md](reviewer.md), along with the commands from step 1 and the **cut list**: every test in the suite still marked Delete or Merge, reviewed or not. A break edits the code, so the reviewers run one at a time. When one turns a cut back to Keep, take that test off the list before briefing the next. When one names a different surviving test as the cover, update the row.

Done when each of those cuts names its break and the surviving test that went red, is shown to guard nothing, or is turned back to Keep, and each Move names the break that turned it red in the cheaper environment or is turned back to Keep.

## 4. Cut

- Delete the tests marked Delete or Merge, matched by their full name, and fold each Merge into its target. For a row of a parameterized test, remove that row and leave the rest. Move each Move test to the cheaper environment.
- Remove the helpers, fixtures and imports only the deleted tests used. If the repo has a tool that finds unused code, run it.
- Run the repo's full check, then the suite as in step 1.

Done when every Delete, Merge and Move verdict is applied and the full check passes. Leave the changes uncommitted for the user to look over.

## 5. Report

Tell the user:

- Tests and time per group, before and after, from the two runs.
- The cuts per rule.
- The protected list, and each break from step 3 with the test that went red.
- The Move later list, as follow-up work.
- Each test file the runner doesn't pick up, and its reason.

Done when the user has all five.
