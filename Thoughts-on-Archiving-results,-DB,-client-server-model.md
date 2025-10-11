# Current Problems

It takes forever to run `blin`, and if something happens during that very long runtime, you lose everything and have to start over.

We can't share data between release managers, or across runs of the tool, so we have to over-test.

# Related Issues

* https://github.com/Raku/blin/issues/41
* https://github.com/Raku/blin/issues/40
* https://github.com/Raku/blin/issues/38
* https://github.com/Raku/blin/issues/9

# Data to Track

**Each test run must track:**

* versions - Args passed into `blin` for From and To versions 
  * _Is this in one of the formats supported by `git rev-parse` (a repository rev) or by Raku version info (a zef/fez version)?_
  * _Is this versions of **Rakudo** or of the **tested module**?_
* arch - Architecture of the pre-built Rakudo used for testing
  * _What is the format here?_
* module - Full name with api/ver/auth as specified as possible
* status - Pass, Fail, Cyclic Dep, etc.
* output - The captured test output
* bisect - If failed, the guilty commit as determined by bisection
* tester - Where/who ran this test.

**And for each module:**

* 1:N bug - Link to bug report in module repo noting issue
  * _Why do you call this a '1:N bug'?_

**Slicing the data:**

* For a given commit/tag, generate a report showing all the failures.
* For a given module, show the history of pass/fails.
* With a client/server model, we can show overall progress of jobs reporting in.

# Functionality Before/After This Work

**Currently:**

* Each run will run the module at the new version, and if that fails, also at the old version.
* The Release Manager runs `blin` "as needed".
* If a module fails release after release, we continue to test it going forward.

**After change:**

* We can check the DB to see if we need to do a run.
* We could setup a job queue where trusted agents could ask for jobs, run the tests, and report back to the server.
   * Would have to be trusted, known users from the community
   * Release Managers could say “this commit needs testing”, which would kick off jobs in the queue.
* With a job queue, we can easily omit repeat failures (say, 2 release in a row) from the queue.
   * If a new version is released under a given auth, that resets the clock.

# Future Ideas

* Provide a badge function for modules to show the latest version of rakudo they passed on?
  * _Mainly for use on raku.land?  Or GitHub also?_
* Hide or remove test runs from non-tagged commits once the corresponding built release is tested.
* Could post-populate the database for previous releases.
