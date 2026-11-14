# Overview

Once a week or on-demand run Blin to
check regressions in the ecosystem modules.

## MoarVM/NQP

If there are any MoarVM commits, bump the NQP dependency on Moar.

For any NQP commits (including MoarVM bumps), bump the Rakudo dependency on NQP.

Doing this per commit allows for a fine-grained bisect to assist in finding any issues.

## Results

Each time you run blin, run it against a specific commit (not HEAD). You may have
to wait for committable to build HEAD before you start your run. On IRC, try:

```
17:44 < [Coke]> c: HEAD e
17:44 < committable6> [Coke], ¦HEAD(a9267d8): «»
```

To see the last commit that has been built. Note that commitable also builds branches,
so you can do a blin run against a commit that hasn't been merged to main yet; however
it must be a commit from the rakudo/rakudo repository.

Each blin is running under a very busy system, and so you may find in the first
run that there are OOM or other failures.

To be sure, you can re-run blin against the same commit with just those modules
that failed.

## Reporting

Ideally, you'll want to take output/failures.md post run (assuming any failures), trim out the output,
and use it to create a blocker ticket at rakudo/rakudo. Depending on irc
presence, announcing the failed modules there may be enough, but to be
sure it gets noticed and resolved, open a ticket. Note that the fix may
end up being on the module itself (in which case open a ticket there also)
 and it may require a new release. Or
the issue may be with a rakudo commit that needs to be updated.

## Misses

Note that there are several modules that currently *always* fail in blin.
Blin will report failures on those that worked in the previous release, but not
on the tested commit. Ideally we want to resolve all blin issues so that are
expected to
* fix all blin bugs
* skip all known failures
* pass everything else each run.
