# Some problems

it takes forever to run blin, and if something happens during the very long runtime, you lose everything and have to start over.

We can't share data between release managers, or across runs of the tool, so we have to overtest.

# some realted issues:
* https://github.com/Raku/blin/issues/41
* https://github.com/Raku/blin/issues/40
* https://github.com/Raku/blin/issues/38
* https://github.com/Raku/blin/issues/9

Each test run:
* commit/tag - args passed into blin for from-to versions
* arch - architecture of the prebuilt raku used for testing (what is the format here?)
* module - full name, with api/version/auth as specified as possible.
* Status - pass, fail, cyclic dep, etc.
* output - the test output
* bisect - if failed, the guilty commit
* tester - where/who ran this test.

Each module
* 1:N bug - link to bug report in module repo noting issue.

Slicing the data:
* For a given commit/tag, generate a report showing all the failures.
* For a given module, show the history of pass/fails.
* with a client/server model, we can show overall progress of jobs reporting in.

# current vs. future

Currently, each run will run the module at the new version, and if that fails, also at the old version. With this, we can check the DB to see if we need to do a run.

Currently, a release manager runs blin as needed. With a DB, we could setup a job queue where trusted agents could ask for jobs, run the tests, and report back to the server.
   * Would have to be trusted agents, known users from the community
   * Release Managers could say “this commit needs testing”, which would kick off jobs in the queue.

Currently, if a modules fails release over release, we continue to test it going forward. With a job queue, we can easily omit repeat failures (say, 2 release in a row) from the queue. (if a new version is released under a given auth, that resets the clock).

# future only
* provide a badge function for modules to show the latest version of rakudo they passed on? Mainly for use on raku.land.
* could post-populate the database for previous releases
* hide or remove test runs from non-tagged commits once the corresponding built release is tested.
