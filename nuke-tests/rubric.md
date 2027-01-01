# Rubric

What a test must do to keep its place. The repo's own testing rules win where they disagree.

## Test the project's logic, never the framework or a library

- Ask of each test: "Which of this project's rules makes it fail when that rule breaks?" If none can, it checks the framework, a library or a fake. Delete it.
- A test of a thin wrapper goes red when the wrapper's own wiring changes. If it stays green without the prop or call the wrapper adds, it tests the library underneath.
- A rule the code already checks when it loads, or the typecheck enforces, needs no runtime test that restates it.
- A test asserts the behavior a constant or a name drives, not the value. A copy of the value goes red only when someone edits it.
- A test asserts what the unit handed a fake, such as the URL it fetched. What the fake hands back is the test's own value.

## Guard a bug a user would hit

- A user is whoever depends on the code: a person using an app, or a developer calling a library or an API.
- Name the bug a change could ship: lost or wrong data, a request that fails or hangs, a guard that lets something through, an error the user can't understand or get past. When the only bug you can name is one no user would notice, delete the test.
- The inputs are ones that can reach the code: what its callers pass, and what an outside source can send, such as a user, another program, a file or older stored data. An input nothing can send tests a case that never happens.

## Keep a guard on what can't be lost

Delete a test that guards one of these only after you break the rule by hand and another test still goes red:

- Stored data: migrations, backups, deletes, and reading what an older version wrote.
- Security: sign-in, permissions, secrets, sandboxing, and checks on untrusted input.
- Money: charges, refunds, balances.
- Actions that can't be undone, or that touch the user's machine or another system.
- Public contracts: an API, a file format or a protocol that others depend on.
- Releases, updates and recovery from a failure, including the words that tell the user what to do next.

## Each test can fail, and alone

- Every test has a break that turns it alone red. Break the behavior, not a line: where the code guards a rule twice, remove both guards.
- An assertion no break reaches is dead, even inside a test that other assertions keep honest.
- Each clause of a test's name is a claim with an assertion that goes red when it's false.
- Each row of a parameterized test is a test. Rows that go red together on every break are one case, so keep one. A limit's two sides are two cases, since an off-by-one turns only one of them red.
- Fold a test without a break of its own into the test that covers it, or delete it.

## Keep each break in the cheapest test that goes red

- When two tests go red on the same break, the cheaper one keeps it: plain code over a browser, a fake over a real outside program, a function call over a rendered component.
- A wider test keeps only the breaks it alone reaches, such as the wiring between units.

## No race, no flake

- A test controls every source of nondeterminism it asserts on: time, ordering, randomness, other processes.
- A flaky test that guards a real bug is a Keep with a race to fix, not a Delete. Note it in its reason.

## Not a unit test, so not judged as one

Leave these as they are, unless the repo's docs say otherwise:

- Type-level tests, such as `@ts-expect-error` lines, which the typecheck runs.
- Tests that call a real outside service on purpose, and the recordings they make.
- A suite that covers every cell of a table on purpose, such as a state machine's transitions.
