# Testing Kuksa-Website Pull Requests

This is a possible workflow

* Create a personal (or organization) fork of this repo, for example
  * It is important that it is a fork where you are allowed to push something to `master` branch,
    and where you could do it without affecting someone else.
* In the fork, enable the workflow/action `Standard Build Check`
* Push your pull-request to the master branch of your personal fork
* This shall trigger the build and upon success the `website` branch shall exist containing the generated files.
* Now enable "Pages" for the `website` branch.

![image](https://github.com/user-attachments/assets/7b579547-dced-4bd7-8327-42d7b6d1e86a)

* Now you should have a running website at a link similar to https://erikbosch.github.io/kuksa-website/
* If everything looks good, add a link to the website in your Pull Request,
  so that committers can inspect the result.

# Release

As of today pages are deployed/released as soon as something is merged to `master`and all CI steps succeed.
