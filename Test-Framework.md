# Description

Testing is a major part of any software project, for many reasons. First, it allows us to verify that a given feature is working as expected when a new feature is added. Second, when we add a new feature, having existing tests allow us to verify that that new feature doesn't break existing behavior. And third, tests also serve as a form of documentation when done well. If you think about it, when we make a new change and get all tests to pass, what we are really doing is documenting the current behavior of the system with all of our tests. In the future, if and when that behavior is modified, that test will fail, notifying us that this behavior has changed. We can then decide if this failure was intentional/expected (and change the test to match the new behavior), or if we have caught a bug (and we need to back and change the implementation of the new feature).

Our test framework contains two broad parts:

1. Command Line Interfaces (CLIs) which are tools that allow you to treat Runtime as a "black box" and provide it inputs by pretending to be Dawn, Shepherd, or Arduino devices connecting / disconnecting from Runtime.
2. Automated Testing which allows us to do the three points mentioned above

## Test Naming Convention

Test Cases (`tc`s) are named like so: `tc_<Github issue number>_<test number>`. The Github issue number is the number of the Github issue that defined that behavior, not the issue that called for the tests. In other words, suppose there is an issue that calls for a certain new feature in Runtime to be added. It's common for there to be a separate issue that is made for writing tests to make sure the new behavior caused by that new feature is being implemented. The `tc` name should reference the issue in which the new feature is described, not the issue that calls for the tests. This is so that if and when that test fails in the future, the person whose changes are causing that test to fail can go back to that Github issue and read the exact definition of the feature for which the failing test was written to test. The "exception" to this rule is our first set of tests, which all reference Github issue 68. That issue contains a link to a master document describing the behavior of Runtime at the time of version 1.0, and so all of the tests in that first set were written to verify Runtime version 1.0 (and to verify that this test framework was functional).

To explain the usefulness of this convention, let's go through an example of a possible workflow:
1. A new feature that implements some new behavior is completed. The issue number that defines this behavior is issue 100, and the person who implemented that behavior has written up a good description of the new behavior, including edge-case handling, in that issue.
2. Tests are written to verify that the new feature is working, numbered `tc_100_1`, `tc_100_2`, `tc_100_3`, and `tc_100_4`. Once those tests pass, they are merged into `master` and become part of the Runtime codebase.
3. Some time later (weeks, months, etc.), a new feature that has some effects on the behavior defined in issue 100 is implemented by a different person.
4. Tests are written to verify that the new feature is working. However, when the test suite is run, we see that `tc_100_1`, `tc_100_2`, `tc_100_3`, and `tc_100_4` all fail. **It is easy for the person writing the tests to determine what previous behavior was being tested with those failing tests, and determine if the tests are failing expectedly (because the newly implemented behavior changed past behavior) or the failing tests are catching a bug in the new implementation!** This is the whole point, because without the convention and the ease of finding the definition of past behavior, it is **really** hard to find what the test was actually supposed to be testing, what feature / behavior was being verified by that test, and whether that behavior needs to change with the new feature.

If new features override the behavior of old features, the test case should retain the same name, but a comment added to the old Github issue referencing the new Github issue saying that the behavior has changed and the test case was modified to reflect that change in behavior. Then, go ahead and modify the test so that it passes and now verifies the new behavior.

# Details

## Process Forking

## Modifying the `PYTHONPATH` for the Executor

## `shm_client` Quirks

## `net_handler_client` Output Suppression

## Output Capture When Running Tests

This logic is in `test.c`, and explains how we are able to record what the test is outputting for comparison after the test has finished while also being able to see the output of the test in real time in the terminal. (This diagram can be found in `docs/Test-Output-Redirect-Logic.png`)

![Test-Output-Redirect-Logic](https://github.com/pioneers/c-runtime/blob/docs_issue_68/docs/Test-Output-Redirect-Logic.png)