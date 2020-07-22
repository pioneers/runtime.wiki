## Project Organization / Conventions

We use Github Issues to track what we're doing and future initiatives to take up. These issues are loaded into a Github Project and assigned to someone. That person (or people) will create a branch off of whichever branch seems logical to branch off of, and do the work there. 

Try to squash your changes locally before pushing to Github, so that you don't clog up the public repo's history with small commits. 

Commit messages should span multiple lines. Most people are taught to commit with `git commit -m "<commit message>"`, but if you drop the `-m` flag and just run `git commit`, `git` will automatically bring up a text editor for you to enter multi-lined commit messages. The first line should be about 5 - 7 words, prepended with an all-caps tag enclosed in square brackets that describes the part of Runtime you were working on. Then, in the lines below, put a bullet-pointed list of items that were completed in that commit. Each line in this list should also be no more than about 10 words. These rules help the messages display well in `git log` commands as well as on Github. Here is an example:
```
[DEV_HANDLER] relayer() calls get_endpoints()

- Allows relayer to try every interface to get endpoints
- Relayer cancels threads only if no interface has the interfaces
- Removed INTERFACE_IDX (which was hardcoding)
- Future: Maybe try every setting on every interface
```
When finished with the feature on your branch, submit a pull request to the branch that you branched off from and request the review of relevant people. Only after someone has reviewed your code and approved the pull request should you then merge (or rebase) your code onto your branch's parent branch (most often `master`).

We do work in two-week cycles. At the beginning of each cycle (or "sprint"), everyone in the project sets goals for what they want to get done during that sprint. At the beginning of each meeting, everyone gives a short update on how they're doing, and what they intend to finish during that meeting. At the end of the cycle, each team member gives a demo of what they finished during that sprint, and the team gives feedback and evaluates the person's work. Of course, this requires the goals to be specific enough to demonstrate during a demo. For example, a goal of "I want to speed up the threads in `dev_handler`" is not specific enough. How will you demonstrate that during a demo? How will you quantify the speedup? How will you measure the speedup? In contrast, a goal of "The executor will be able to successfully terminate student code when Dawn disconnects" is specific enough. You can very clearly demonstrate that this occurs during a demo.

TODO: For coding style conventions, see our style guide.