<!--
Thanks for contributing to duct!
It is fine to open a PR without an issue; if it fixes one, write "Closes #N" below.
-->

## What does this PR do?

<!-- What changes, and why. -->

## How do you use duct?

<!--
Optional, but we love hearing this.
What do you wrap with duct (HPC jobs, pipelines, benchmarks, CI...) and what do you do with the logs?
Did you hit the problem this PR fixes in your own use?
Real use cases shape where duct goes next.
-->

## Does this change the user interface?

<!--
This decides the release label (see CONTRIBUTING.rst). Check all that apply.
"User interface" means CLI flags, env vars, output files and their fields (info.json, usage.jsonl), `ls`/`pp`/`plot` output, and the summary format.
-->

- [ ] No: internal change, bug fix, docs, or tests only
- [ ] Adds to it (new flag, field, or subcommand); existing usage keeps working
- [ ] Changes or removes existing behavior (a renamed or removed flag or field, a changed default, a schema change)

<!--
If it changes or removes behavior, can old usage keep working?
We prefer a backwards-compatible shim (e.g. accept the old flag, read the old schema) over a break.
If it can't keep working: what breaks, and how does a user migrate?
-->

## Checklist

- [ ] Tests added or updated (`tox`), and they fail without the fix if this is a bug fix
- [ ] Docs / `--help` text updated if behavior changed
- [ ] If an AI tool wrote any of this: I said above which tool and for what, and I have read, understood, and run all of it myself (see "AI-assisted contributions" in CONTRIBUTING.rst)
- [ ] PR title reads well as a changelog entry (we release with `auto`; see CONTRIBUTING.rst)
