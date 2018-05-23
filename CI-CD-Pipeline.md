## Jenkins

- Jenkins is the CI/CD tool being used for this project.
- Currently it is running on the same server as the app.
- Contributors should be able to access the Jenkins web interface and
  login via Github.

## Build Process

1. A contributor pushes a commit to github.
2. The commit triggers a build with the new changes.
3. Jenkins sets up the new build and runs unit tests.
4. If the tests fail, the build is marked as a fail.
5. If the test succeeds, there are two possibilities.
    1. The current branch is master, so it deploys the latest changes.
    2. The current branch is master, so the build stops successfully.

## Issues

- Jenkins is down. Fix by logging into the server and running `sudo service jenkins restart`.