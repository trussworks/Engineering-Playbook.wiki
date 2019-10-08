# [Tools and Practice](../README.md) / Source Control

## Overview

Source control has less to do with the VCS system you use, and more to do with the stages code goes through on the journey from inside a developer's head, tested and merged into the main line, deployed to production, and thence in time to being identified as that accursed legacy system that is causing all the problems.

## Repo maintenance and hygiene

* Avoid including files in source control that are specific to your development machine or process.
* Ignore files that are specific to your machine or process in your
`~/.gitignore_global` as opposed to your repo's `.gitignore`.
* Delete local and remote feature branches after merging. This can be automated
on the GitHub side with [Probot](https://probot.github.io/apps/delete-merged-branch/).
Locally, you can add an alias to your `~/.gitconfig` file. Example:

  ```
  [alias]
    fresh = "!git co master && git pull && git branch --merged | grep -v '\\*' | xargs -n 1 git branch -d"
  ```

  Then instead of doing the typical `git checkout master && git pull`, you would
  only run `git fresh`.

### GitHub repo settings

* [Protect the master branch](https://help.github.com/en/articles/configuring-protected-branches)
by turning on the following settings at a minimum:

  * Require pull request reviews before merging
  * Require status checks to pass before merging
  * Include administrators

* Under `Settings->Merge button`:
  * Uncheck all options except for `Allow merge commits` because it's the only
  one that allows deleting local branches with `-d`. We should never have to use
  `-D` to delete a branch.

## PR size

Pull requests should be small and focused enough to be reviewable in under 15,
or ideally under 5, minutes.

## Git workflow

### Fork vs clone

If it's a repo you have write and push access to, clone it. Otherwise, fork it.

### Cloning with SSH vs HTTPS

Do we have strong opinions on this?

### Merge vs rebase

#### TL;DR

If you care about keeping a clean commit history, where each commit has a great
message, represents a meaningful change, and passes tests and other checks, you
should use `rebase`. A history that is easy to read and follow is more valuable
than one that is hard to understand. The full history remains available via
`git reflog`.

The closest we can come to the best of both worlds is to use `merge` locally,
and then squash commits via the GitHub website. This comes with two downsides
though: we are forced to use `-D` to delete local branches, and we become
dependent on GitHub.

#### Merge

Pros:

* Safer since you don't have to force push
* History does not change, and includes the good, bad, and ugly

Cons:

* Noisier history with commits that don't add any value and that
can cause confusion when reviewing the log
* Not all commits might pass tests, making debugging hard
* Cannot use interactive rebase to squash and/or reorder commits
* Increases risk of losing code when handling conflicts due to working with
multiple commits, some of which might be broken.

Ways to mitigate cons:

* There is a way to squash commits locally without `rebase`, but it involves
[several steps](https://gist.github.com/n00neimp0rtant/9515611), the last of
which requires a force push, which defeats the purpose of using `merge`, and
does not allow reordering or choosing more than one commit.

* You can use `merge` locally, and then squash and reorder commits on GitHub
right before merging, but that forces you to delete local branches with `-D`,
which we don't think anyone should have to do.

#### Rebase

Pros:

* Cleaner, more meaningful, easier to understand commit history
* Easier to keep only commits that pass tests, which makes debugging
easier with tools like `git bisect`.
* Safer and easier to handle conflicts when commits are squashed
* Easier to revert bad commits
* Easier to change commit messages in a series of commits. We value great commit
messages, so it should be easy to improve any message in a series of commits.
* Allows reordering commits for more meaningful grouping. For example, you might
have a PR with several commits that each update a dependency. If the tests fail
due to a dependency in the middle, you'll want to fix that in a separate commit,
then rebase interactively to move the fix under the dependency commit and
combine it with `fixup`, then edit the commit message to explain what had to
change after updating the dependency.

Cons:

* Riskier since it requires a force push
* Rewrites history

Ways to mitigate cons:

* Protect the master branch from force pushes
* Agree on a process where once a PR is under active review, no force pushes
until the PR is approved and ready to be merged.
* Original history can be viewed with `git reflog`

#### Examples of popular repos that enforce rebase and squash

* [Rails](https://edgeguides.rubyonrails.org/contributing_to_ruby_on_rails.html#squashing-commits)
* [Django](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/working-with-git/#rebasing-branches)
* [Golang](https://golang.org/doc/contribute.html#make_branch)
* [Homebrew](https://docs.brew.sh/How-To-Open-a-Homebrew-Pull-Request#following-up)
* [Hugo](https://github.com/gohugoio/hugo/blob/master/CONTRIBUTING.md#code-contribution-guidelines)
* [React](https://github.com/facebook/react)
* [Bootstrap](https://github.com/twbs/bootstrap/blob/master/.github/CONTRIBUTING.md#pull-requests)
* [Electron](https://electronjs.org/docs/development/pull-requests#step-6-rebase)
* [Node](https://github.com/nodejs/node/blob/master/doc/guides/contributing/pull-requests.md#step-5-rebase)

#### Examples of popular repos that enforce merge

I'm trying to avoid confirmation bias, but I haven't found any yet. If you know
of any, please add them. I found some that don't enforce any specific workflow,
and most of them say they will squash your commits via the GitHub interface.

### Typical workflow

Clone the repo locally (example below uses SSH):

```
git clone git@github.com:trussworks/Engineering-Playbook.git
cd Engineering-Playbook
```

Create a local feature branch based off master. Start the branch name with your
initials. For example: `mb-git-worfklow`. If the branch is related to a Pivotal
story, add the story's ID to the end of the branch: `mb-git-workflow-166068559`

```
git checkout master
git pull
git checkout -b <your-initials-branch-name-optional-pivotal-story-id>
```

To rename a branch:

```
git checkout <branch-you-want-to-rename>
git branch -m <new-branch-name>
```

Note that if there is already an active PR for your branch, and if people have
already started commenting on it, you should not rename your branch, because
that will create a separate branch and you will have to open a new PR for it.
If you want to rename a branch that you already pushed to GitHub, but that
hasn't been reviewed yet, run the following commands:

```
git checkout old_branch
git branch -m new_branch                   # Rename branch locally
git push origin --delete old_branch        # Delete the old remote branch
git push --set-upstream origin new_branch  # Push the new branch, set local branch to track the new remote
```

As you work locally, before pushing to GitHub, feel free to amend and/or squash
your commits to keep the history meaningful and concise. For example, if you
made a commit, and then realized you made a typo, you can amend the previous
commit:

```
git commit --amend
```

When the feature/fix is complete and tests pass, rebase to incorporate upstream
changes.

```
git fetch origin
git rebase origin/master
```

Resolve any conflicts manually. If the conflicted file was deleted on the master
branch, remove it from your branch:

```
git rm <conflicted_file>
```

Otherwise, add it:

```
git add <conflicted_file>
```

Continue the rebase:

```
git rebase --continue
```

If you've created more than one commit, use
`[git's interactive rebase](https://help.github.com/en/articles/about-git-rebase)`
to squash them into cohesive commits with good messages. Each commit must be
green (builds and passes tests, CI, and other checks):

```
git rebase -i origin/master
```

For each meaningful commit, write a
[good commit message](https://chris.beams.io/posts/git-commit/) following these
seven rules:

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

Example:

```
Replace chromedriver-helper with webdrivers

`chromedriver-helper` says in bold on their README that they are no
longer maintaining it and that people should use `webdrivers` instead.

Additionally, `webdrivers` has a very useful feature that will
automatically use the right version of `chromedriver` based on the
version of Chrome that is installed on the machine. This was not
possible with `chromedriver-helper`, which made it harder to deal with
versioning locally and in Circle CI.

Resolves #123
```

Push your branch:

```
git push origin <branch-name>
```

Submit a GitHub pull request.

Ask for a [code review](../code-reviews/README.md) in the project's Slack
channel, and/or via the GitHub site.

Once you push to GitHub, only make changes via new commits, as opposed to
amending or rebasing, to make it easier for reviewers to see what has changed
since they last provided feedback. If you need to make a minor change to an
earlier commit, take advantage of the `--fixup` flag, coupled with the
`--autosquash` flag for interactive rebase, which you should enable globally:

```
git config --global rebase.autosquash true
```

```
git commit --fixup <first-few-chars-of-earlier-commit-SHA>
```

You can also search for the commit by a string in its message:

```
git commit --fixup :/unique-string-in-recent-commit-message
```

thoughtbot has a great blog post about
[auto-squashing git commits](https://thoughtbot.com/blog/autosquashing-git-commits).

Once the PR has been approved, rebase against master again to pick up any
changes:

```
git fetch origin
git rebase origin/master
```

Fix conflicts as before if necessary, and continue the rebase. Then squash the
commits you made during code review into meaningful ones:

```
git rebase -i origin/master
```

Force push the branch back up to GitHub:

```
git push --force-with-lease origin <branch-name>
```

The `--force-with-lease` flag is safer than `-f` because it only allows you to
force push if no one else (including you, on a different computer for example)
has pushed changes to that same branch in the meantime. If git rejects your
push, `git pull` to incorporate the remote changes, then try again.

### Resources

* <https://thoughtbot.com/blog/git-interactive-rebase-squash-amend-rewriting-history>
* <http://justinhileman.info/article/git-pretty/>

## Tools

### Git

> [Git](https://git-scm.com/) is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.

### pre-commit

> A framework for managing and maintaining multi-language pre-commit hooks.

We use [pre-commit](https://pre-commit.com/) at Truss to easily add git hooks to our Git repos. This allows us to automate things like checking for merge conflicts or mistakenly adding secret keys in our code. See [this example](https://github.com/trussworks/circleci-docker-primary/blob/master/.pre-commit-config.yaml) pre-commit config file from one of our projects.

### pre-reqs

> A tool to check your project prerequisites so your engineers don't have to.

We use [pre-reqs](https://github.com/trussworks/prereqs) to bootstrap system pre-requisites that are required to run the code we push to Github.

<!---
## Contents

* [Branch Management](./branches.md)
* [Pull Requests and Code reviews](./prs.md)

--->
