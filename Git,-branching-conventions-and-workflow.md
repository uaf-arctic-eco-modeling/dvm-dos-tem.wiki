Ideas for a set of conventions that might make it easier to use git amongst our group.

 - branch naming
  * Prefix for 'private' branches that may get rebased and therefore 
    should not be pulled from. 'PRI-' maybe or 'DNP-' for "do not pull"
  * Prefix or convention for "science" vs "infrastructure" branches?
    The idea being that 

Note: Problem with merge workflow as opposed to the rebase is that the
default merge messages can a) clutter the history and b) end up downright
confusing if end up changing a branch name at a later date. For instance
if I have a long-running branch with a large feature I am working on
and I need to get updates from upstream, if I choose to merge into my 
"long-running-branch":

    $ git checkout long-running-branch
    (long-running-branch)$ git pull upstream devel

Then I get a merge message by default that starts with this:

> Merge branch 'devel' from github.com:the-upstream/special-project into 'long-running-branch'

All well and good, but later, when I understand the nature of the work
on 'long-running-branch' a bit better, I may want to re-name it:

    (long-running-branch)$ git checkout -b more-descriptive-name
    (more-descriptive-name)$ git branch -D long-running-branch

While renaming the branch is not a problem in and of itself, the merge 
commit's title will contain "...into 'long-running-branch'". The 'long-
running-branch' no longer exists, so the merge commit message will be co
fusing to anyone who was not involved with 'long-running-branch' or forgot
about it. Without good commit messages, it is harder to understand the 
history and without a good understanding of the history it is easy to 
lose control of the project.