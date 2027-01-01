# AI Skills

AI skills from your neighborhood Qodesmith

## Requirements

`implement-next` and `review-gauntlet` need [Matt Pocock's skills](https://github.com/mattpocock/skills) installed, and set up in the repo you use them in by running `setup-matt-pocock-skills`. Both check for what they need and stop if something is missing. They work with whichever issue tracker that setup configured: GitHub, GitLab, local markdown files, or another such as Linear or Jira.

- `implement-next` uses `implement`, `tdd` and `code-review`, plus `pr` from this repo. It also needs the triage labels, which the setup only creates when the `triage` skill is installed.
- `review-gauntlet` uses `code-review`.

`nuke-tests` needs the `tdd` skill from Matt Pocock's skills, with no setup. It also needs a clean `git status` and a passing test suite before it starts.
