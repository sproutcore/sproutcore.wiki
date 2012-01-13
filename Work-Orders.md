# Work Orders

The SproutCore development effort is in a large part based on a proposal system, where proposals are added as Github issues so that interested parties can comment on and counter-propose all directional changes whether large or small.  In order to facilitate the next step, which is to get volunteers to tackle the proposals that have achieved enough support, we've created this living document to track community work orders.

Open work orders are listed below.  Please consider volunteering to work on a proposal and indicate your efforts so that the work isn't duplicated.  Ideally, we would like to see volunteers self-organize into dedicated work teams as necessary so that the work orders don't stall if one volunteer has other commitments to attend to.

## [Work Order: Fix Unit Tests](#fix-unit-tests)

### Info
**Date:** Jan. 13, 2012

**Originating Proposal:** (typically this would be a Github issue)

**Target:** 1.7.2

**Blocked by:** none

### Description
The required work includes submitting fixes to ensure that all unit tests pass in master.  This should be done in order to release version 1.7 final.  Please attach your name(s) to a framework's unit tests if you are going to work on fixing them.  The unit tests are accessible at these URLs:

* [http://localhost:4020/sproutcore/ajax/tests.html]()
* [http://localhost:4020/sproutcore/bootstrap/tests.html]()
* [http://localhost:4020/sproutcore/core_foundation/tests.html]()
* [http://localhost:4020/sproutcore/datastore/tests.html]()
* [http://localhost:4020/sproutcore/datetime/core/tests.html]()
* [http://localhost:4020/sproutcore/designer/tests.html]()
* [http://localhost:4020/sproutcore/desktop/tests.html]()
* [http://localhost:4020/sproutcore/formatters/tests.html]()
* [http://localhost:4020/sproutcore/foundation/tests.html]()
* [http://localhost:4020/sproutcore/jquery/tests.html]()
* [http://localhost:4020/sproutcore/runtime/tests.html]()
* [http://localhost:4020/sproutcore/routing/tests.html]()
* [http://localhost:4020/sproutcore/statechart/tests.html]()
* [http://localhost:4020/sproutcore/template_view/tests.html]()

### Acceptance Criteria
All unit tests pass.

### WORK LOG
**AJAX**

- 01/11: 5 failing tests.  Chrome 16.0.912.75 (OS 10.7.2)
- 01/11: Tyler Keating (tyler@sproutcore.com) working on it
- 01/11: Fixes 4 tests: https://github.com/sproutcore/abbot/commit/12a90b5a6346550dcd4a06a72ab51e4435965f51
- 01/11: 1 Unit Test Failing: 'body should be an error'

**BOOTSTRAP**

- 01/13: 6 failing tests.  Chrome 16.0.912.75 (OS 10.7.2)
- 01/13: Tyler Keating (tyler@sproutcore.com) working on it
- 01/13: Proposed fix for all tests: https://github.com/sproutcore/sproutcore/pull/658
- 01/13: NOTE: I would like to see if I can make the proposed fix slightly less verbose when comparing versions and I would like to also go through all previous uses of SC.browser values and set them up with the new usage.  In particular, a lot of existing version comparisons fail if the version contains a letter like 'b' for beta and a lot of existing comparisons aren't very future proof.

**CORE_FOUNDATION**

- 01/13: 12 failing tests, 13 warnings.  Chrome 16.0.912.75 (OS 10.7.2)

**DATASTORE**

- 01/13: 1 failing test.  Chrome 16.0.912.75 (OS 10.7.2)

**DATETIME**

- 01/13: 22 tests pass!  Chrome 16.0.912.75 (OS 10.7.2)

**DESKTOP**

- 01/13: 11 failing tests.  Chrome 16.0.912.75 (OS 10.7.2)

**FORMATTERS**

- 01/13: 157 failing tests!  Chrome 16.0.912.75 (OS 10.7.2)

**FOUNDATION**

- 01/13: 1 failing test.  Chrome 16.0.912.75 (OS 10.7.2)

**JQUERY**

- 01/13: No tests?

**RUNTIME**

- 01/13: 2 failing tests, 2 warnings.  Chrome 16.0.912.75 (OS 10.7.2)

**ROUTING**

- 01/13: 18 tests pass!  Chrome 16.0.912.75 (OS 10.7.2)

**STATECHART**

- 01/13: 209 tests pass!.  Chrome 16.0.912.75 (OS 10.7.2)

**TEMPLATE_VIEW**

- 01/13: 2 warnings.  Chrome 16.0.912.75 (OS 10.7.2)