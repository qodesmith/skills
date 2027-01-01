# Over-cut reviewer brief

You check cuts that pin a real bug, or sit in an area of the protected list (`rubric.md` § Keep a guard on what can't be lost). You didn't audit these files, so judge each cut fresh.

For each Delete or Merge you're given:

1. Break the rule the test guards by hand: the behavior, not a line, so where the code guards it twice, remove both guards. For a pinned bug, undo its fix. Run the test being cut and see it go red. If it stays green, try another break; if none turns it red, it guards nothing and the cut stands.
2. For a Merge, fold the cut test's assertions into its target first, as the parent will, and run the target as merged.
3. Run every test that reaches the broken code, directly or through other modules, with the runner's own option for it if it has one. If it has none, no surviving test goes red, or the broken file is one the code reads or spawns at runtime (such as a migration's `.sql`), run the whole suite before turning the cut back to Keep.
4. Record which surviving test goes red, leaving out the one being cut.
5. Restore the code, and confirm `git status` is clean before the next cut.

A cut whose break turns the cut test red and no surviving test goes back to Keep.

Done when every cut you were given names its break and either the surviving test that went red, Keep, or that no break turns it red.
