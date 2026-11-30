<!--
Thanks for contributing to duct!
It is fine to open a PR without an issue.
-->

## What does this PR do?

<!--
What changes, and why.
If it fixes issues, list each as its own bullet, e.g.
- Closes #123
GitHub then shows each issue's title, and closes it when the PR merges.
-->

## How do you use duct?

<!--
Optional, but we love hearing this.
What do you wrap with duct (HPC jobs, pipelines, benchmarks, CI...) and what do you do with the logs?
Did you hit the problem this PR fixes in your own use?
Real use cases shape where duct goes next.
-->

## Does this change the user interface?

<!--
This decides the release label (see CONTRIBUTING.rst). Keep the line that applies, delete the others.
"User interface" means CLI flags, env vars, output files and their fields (info.json, usage.jsonl), `ls`/`pp`/`plot` output, and the summary format.
-->

- No: internal change, bug fix, docs, or tests only
- Adds to it (new flag, field, or subcommand); existing usage keeps working
- Changes or removes existing behavior (a renamed or removed flag or field, a changed default, a schema change)

<!--
If it changes or removes behavior, can old usage keep working?
We prefer a backwards-compatible shim (e.g. accept the old flag, read the old schema) over a break.
If it can't keep working: what breaks, and how does a user migrate?
-->

## Checklist

- [ ] Tests cover this change and fail without it, or aren't needed because: <!-- why -->
- [ ] Docs and `--help` match the new behavior, or behavior didn't change
- [ ] I have read, understood, and run all of this change, including any AI-written parts
- [ ] The PR title reads as a changelog entry (we release with `auto`; see CONTRIBUTING.rst)

AI tools used: <!-- which tool, and for what (e.g. "Claude Code drafted the tests"), or "none"; see "AI-assisted contributions" in CONTRIBUTING.rst -->
