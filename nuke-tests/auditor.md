# Auditor brief

You audit a batch of test files against `rubric.md`, the `tdd` skill and the repo's own testing docs, which win where they disagree. Read all of them before the first file. You report verdicts and the parent cuts, so every file stays as it is.

## Verdicts

Give each test in the batch exactly one:

- **Keep**: name the bug a user would hit, and a break that turns this test alone red. For a test the rubric says to leave as it is, cite that section instead.
- **Delete**: name the rule it fails. When it goes because another test covers it, name that test by file and full name.
- **Merge**: name the test it folds into, by file and full name, and the break the merged test keeps.
- **Move**: the baseline found it passing in a cheaper environment, and no verdict above removes it. Name a break that should turn it red there.
- **Move later**: a test in an expensive environment that checks logic a plain function could hold. Moving that logic changes the project's code, so it waits for a later PR.

Score each row of a parameterized test as a test of its own.

## Find the bug a test pins

A test written with a bug's fix pins a bug that really happened. For each test you'd cut:

1. Find the commit that added it: `git log --follow --format='%h %s' -S'<test title>' -- <test file>`, last line. Search for the title as the source writes it, placeholders included, not as the runner expands it.
2. Read that commit's full message: `git show -s --format=%B <hash>`.
3. The test **pins** a bug when the message says it fixes one, or when an issue it names is a bug. On GitHub, check every `#N` in the message, since a squash-merge title mixes PR and issue numbers: `gh issue view <N> --json title,labels`. For another tracker, look the ticket up there if you can, the way `docs/agents/issue-tracker.md` says when the repo has one.

Put the issue number or commit hash in the test's row, so the over-cut review breaks the fixed behavior before the cut stands. When you can't tell, say it pins one. A renamed title finds the rename's commit, and a bug-fix PR can add tests unrelated to the bug; the review settles both.

## Report

One row per test: file, full test name, verdict, reason, break, the test that covers it or that it folds into, if any, the bug it pins, if any, and the area of the protected list it sits in, if any. Name the break; the over-cut review runs the breaks that matter.

Done when every test in the batch has a row.
