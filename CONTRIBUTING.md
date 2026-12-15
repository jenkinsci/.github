# Contributing

**Table of Contents**

- [Newcomers](#newcomers)
- [Useful links](#useful-links)
- [Source code contribution ways of working](#source-code-contribution-ways-of-working)
  - [Recommended workflow for a bug fix](#recommended-workflow-for-a-bug-fix)
  - [Avoid some common mistakes](#avoid-some-common-mistakes)
  - [Review etiquette](#review-etiquette)
- [Run Locally](#run-locally)
  - [IDE configuration](#ide-configuration)
  - [CLI](#cli)
  - [Debugging](#debugging)
  - [Run automated tests](#run-automated-tests)

**Never report security issues on GitHub, public Jira issues or other public channels (Gitter/Twitter/etc.),
follow the instruction from [Jenkins Security](https://www.jenkins.io/security/#reporting-vulnerabilities) to
report it on [Jenkins Jira](https://issues.jenkins.io/).** For issues related to Jenkins infrastructure services, please report them on [Jenkins Infrastructure Help Desk](https://github.com/jenkins-infra/helpdesk/issues/).

In the Jenkins project we appreciate any kind of contributions: code, documentation, design, etc.
Any contribution counts, and the size does not matter!
Check out the [contributing page](https://jenkins.io/participate/) for more information and links!

Many plugins and components also define their own contributing guidelines and communication channels.
There is also a big number of [chat channels](https://jenkins.io/chat/) and threads on the [community forums](https://community.jenkins.io/).

| NOTE: This is a default CONTRIBUTING page for all repositories in Jenkins. Every plugin/component is its own sub-project which may deviate in its rules. Guidelines and channel links in repository CONTRIBUTING/README pages, if any, take precedence over this page. |
| --- |

## Newcomers

If you are a newcomer contributor and have any questions, please do not hesitate to ask in the [Newcomers Gitter channel](https://app.gitter.im/#/room/#jenkinsci_newcomer-contributors:gitter.im).

## Useful links

* [Jenkins: Participate and Contribute](https://jenkins.io/participate/)
* [Slides: Contributing to Jenkins - it is all about you](https://docs.google.com/presentation/d/1JHgVzWZAx95IsUAZp8OoyCQGGkrCjzUd7eblwd1Y-hA/edit?usp=sharing)

## Source code contribution ways of working

- For larger contributions create an issue for any required discussion.
- Implement solution on a branch in your fork.
- Make sure to include issue ID (if created) in commit message, and make the message speak for itself.
- Once you're done create a pull request and ask at least one of the maintainers for review.
- Remember to title your pull request properly as it is used for release notes.

### Recommended workflow for a bug fix

Following these steps saves time for you and for reviewers:

1. **Reproduce the bug first.** Confirm you can see the problem before you change anything. Otherwise you risk fixing the wrong thing or changing more than is needed.
2. **Read and follow the contributing guide** of the repository you are changing (this page is only the default).
3. **Make the fix.** Keep the change small and focused.
4. **Test the fix interactively** (see [CLI](#cli)) and confirm the original problem is gone.
5. **Step through the fix in a debugger** (see [Debugging](#debugging)) so you see your change execute and can catch logic errors yourself.
6. **Write automated tests** that fail without your fix and pass with it. This prevents regressions and saves reviewers from re-testing by hand.
7. **Run the automated tests locally** (see [Run automated tests](#run-automated-tests)) before you push, so you do not find failures for the first time on ci.jenkins.io.
8. **Open the pull request using the pull request template** and complete every section. Missing information slows down the review.

### Avoid some common mistakes

**Do**
- Reproduce the bug before trying to fix it.
- Use the repository pull request template and fill in all of it.
- Read the repository contributing guide.
- Test your changes interactively, in a debugger, and with automated tests.
- Run automated tests locally before submitting a pull request.
- Maintain the pull request until it is merged.  Respond constructively to reviewer feedback and automated reviews. Ideally, respond to post-merge bug reports.
- Respect each other's time. Many people contribute in their spare time.
- Prefer small pull requests.

**Do not**
- Reformat lines that are not part of your feature or fix within your pull request.
- Commit unrelated files. Separate improvements should be separate pull requests.
- Apply your own standards (code structure or formatting, Maven plugins) that do not align with existing practices in the repository.
- Skip or ignore items in the pull request template.
- Leave review comments unanswered.
- Ask/ping maintainers too soon/frequently.
- Ask for a review or status update repeatedly or too soon (see below).

### Review etiquette

- Respond to every review comment, either with a change that addresses it or with a clear, concise explanation of why you are not making the change.
- Wait at least **3 days** before asking for a review or an update on the status of a contribution. Reviewers work in many places and contribute from their limited time.

## Run Locally

The prerequisites for Java and Maven are documented on the [preparation](https://www.jenkins.io/doc/developer/tutorial/prepare/) page on jenkins.io.

### IDE configuration

See [IDE configuration](https://jenkins.io/doc/developer/development-environment/ide-configuration/).

### CLI

- Use the below commands.

```console
$ mvn hpi:run
```

```text
...
INFO: Jenkins is fully up and running
```

- Open <http://localhost:8080/jenkins/> to test the plugin locally.

Some plugins use multi module maven builds and you may need to change your `hpi:run` command to be run from the child directory, and build the other modules first.

```console
$ mvn install -P quick-build
$ mvn -f plugin hpi:run
```

### Debugging

Run the plugin with the Maven debug launcher and attach your IDE debugger to port 8000:

```console
$ mvn hpi:run -Dmaven.hpi.debug=true -Dmaven.hpi.debug.port=8000
```

Set a breakpoint on the code you changed, trigger the behavior in the browser, and confirm the code runs the way you expect.

See the [IDE configuration](https://jenkins.io/doc/developer/development-environment/ide-configuration/) page for setting up a remote debug session.

### Run automated tests

Run the full test suite before you open a pull request:

```console
$ mvn clean verify
```

To run a single test class or method while iterating:

```console
$ mvn test -Dtest=MyClassTest
$ mvn test -Dtest=MyClassTest#myMethod
```

See [Jenkins testing documentation](https://www.jenkins.io/doc/developer/testing/) for more on unit tests and the Jenkins Test Harness.
