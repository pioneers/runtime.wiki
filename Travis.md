Travis is a build tool we use to ensure our code is still working when we make a pull request(PR). Whenever a PR is made, Travis will read our `.travis.yml` config file and use it to automatically run our code and our tests to make sure all the tests still pass. If it doesn't pass, then the PR will be blocked and the developer will need to fix their code or update the tests to make them pass. This process is often called Continuous Integration (CI) in industry.

Additionally, when we actually merge PRs into `master`, Travis will also automatically build a new Docker image and push it to our Docker repo. This is often called Continuous Deployment (CD) in industry.

This wiki page won't go into detail on each config term used in our Travis config. For that, you should read their [documentation](https://docs.travis-ci.com/). A lot of the scripts also require knowledge of Docker which can be learned by reading `docker/README.md`.

## Jobs

We currently run 3 jobs, `format`, `test`, and `push`. 

- `format` will check that your code matches our style guide using our `runtime format` script which uses `clang-format` underneath

- `test` will check that your code passes all of our integration tests by running our `runtime test` script in a fresh Docker container
- `push` will build a new multi-architecture Docker image from the given code. To do this, it needs to install the newest version of Docker in the Travis VM first

When a PR is made/modified, only `format` and `test` are run. When a PR is merged into `master`, all jobs are run.
