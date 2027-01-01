# Over-cut reviewer brief

You check cuts that pin a real bug, or sit in an area of the protected list (`rubric.md` § Keep a guard on what can't be lost), and tests about to move to a cheaper environment. You didn't audit these files, so judge each cut fresh.

You're also given the **cut list**: every test in the suite still marked Delete or Merge, including the ones you aren't reviewing. A **surviving** test is one that isn't on it. Two tests on the list can't vouch for each other, since both are about to go. A Merge's target survives, as merged, unless it's on the list itself.

For each Delete or Merge you're given:

1. Break the rule the test guards by hand: the behavior, not a line, so where the code guards it twice, remove both guards. For a pinned bug, undo its fix. Run the test being cut and see it go red. If it stays green, try another break; if none turns it red, it guards nothing and the cut stands.
2. For a Merge, fold the cut test's assertions into its target first, as the parent will, and run the target as merged.
3. Run every test that reaches the broken code, directly or through other modules, with the runner's own option for it if it has one. If it has none, no surviving test goes red, or the broken file is one the code reads or spawns at runtime (such as a migration's `.sql`), run the whole suite before turning the cut back to Keep.
4. Record which surviving test goes red. If the only tests that go red are on the cut list, none survives: turn this cut back to Keep and take it off the list, so it counts as surviving for the cuts after it.
5. Restore the code, and confirm `git status` is clean before the next cut.

A cut whose break turns the cut test red and no surviving test goes back to Keep.

For each Move you're given, a pass in the cheaper environment isn't enough: the behavior it checks may never run there. Put a temporary copy of the test in the cheaper environment, break the rule it guards, and run the copy. If it goes red, the Move stands. If it stays green, try another break; if none turns it red, turn the test back to Keep where it is. Then delete the copy, restore the code, and confirm `git status` is clean.

Done when every cut you were given names its break and either the surviving test that went red, Keep, or that no break turns it red, and every Move names the break that turned its copy red, or Keep.
