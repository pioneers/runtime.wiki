This page will attempt to discuss the reasoning behind the test naming convention, and how the framework works.

# Test Naming Convention

Recall that the naming convention for our tests is `tc_<Github issue number>_<test_number>`. The issue number that is linked in the test case name is the issue that defines the behavior that the test is verifying. This underscores the importance of having thoroughly defined behavior in the issue descriptions and conversation.

To explain the usefulness of this convention, let's go through an example of a possible workflow:
1. A new feature that implements some new behavior is completed. The issue number that defines this behavior is issue 100, and the person who implemented that behavior has written up a good description of the new behavior, including edge-case handling, in that issue.
2. Tests are written to verify that the new feature is working, numbered `tc_100_1`, `tc_100_2`, `tc_100_3`, and `tc_100_4`. Once those tests pass, they are merged into `master` and become part of the Runtime codebase.
3. Some time later (weeks, months, etc.), a new feature that has some effects on the behavior defined in issue 100 is implemented by a different person.
4. Tests are written to verify that the new feature is working. However, when the test suite is run, we see that `tc_100_1`, `tc_100_2`, `tc_100_3`, and `tc_100_4` all fail. **It is easy for the person writing the tests to determine what previous behavior was being tested with those failing tests, and determine if the tests are failing expectedly (because the newly implemented behavior changed past behavior) or the failing tests are catching a bug in the new implementation!** This is the whole point, because without the convention and the ease of finding the definition of past behavior, it is **really** hard to find what the test was actually supposed to be testing, what feature / behavior was being verified by that test, and whether that behavior needs to change with the new feature.

If new features override the behavior of old features, the test case should retain the same name, but a comment added to the old Github issue referencing the new Github issue saying that the behavior has changed and the test case was modified to reflect that change in behavior. Then, go ahead and modify the test so that it passes and now verifies the new behavior.

# How it Works: Big Picture

# How it Works: Details

## Finding the `student_code` Folder From `executor_client`

## `shm_client` Quirks

## `net_handler_client` Output Suppression

## Output Capture When Running Tests

This logic is in `test.c`, and explains how we are able to record what the test is outputting for comparison after the test has finished while also being able to see the output of the test in real time in the terminal. (This diagram can be found in `docs/Test-Output-Redirect-Logic.png`)

![Test-Output-Redirect-Logic](https://github.com/pioneers/c-runtime/blob/docs_issue_68/docs/Test-Output-Redirect-Logic.png)