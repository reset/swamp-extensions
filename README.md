# swamp-extensions

> Retired on December 1, 2026. Strip Mall Karate Company divested from Swamp on November 24, 2026:
> SMK implements its own data layer (`smk record` and `smk run`) and nothing of ours runs Swamp any
> more. No flight runs, no extension is published from here, and the repository is archived as the
> record of what each adapter needed. The sources stay under their MIT licence. Nothing below is
> maintained.

Swamp Club workspace, workflows and extension sources for SMK's game-development vertical. See
AGENTS.md for the rules this repository keeps and the wiki pages that hold the plan.

```sh
direnv allow            # the dev shell: smk, deno, swamp, the checks
make ci                 # smk's checks, then bin/test
swamp workflow validate host-report
```
