## Best practices in FOSS development

* It is agreed that the development guidelines should remain very simple. The typical contribution workflow is to start a branch from the current master (in a fork for external developers) and the pull request is also made to master.
* New features must have documentation and tests. Some PEP8 requirements (with exceptions, which are described by project) must be followed.
* A need for a tutorial or template on how to properly log events inside a WPS and how to write WPS tests is identified.
* The release cycle for birdhouse is roughly 2-3 months, coinciding with the video conference meetings.
* There is a suggestion to clean up repositories that have a lot of obsolete branches. Deleted branches still maintain their commits in the history if they were merged at some point.
* It is strongly suggested that before creating a feature branch to work on, there should be an issue created to explain & track what is being done for that feature.

## Contribute Code

### The formal way

The formal way to contribute code is recommended for stable/productive code repositories which have two or more developers:

* Choose the GitHub repository where you want to contribute.
* Open an issue on GitHub at this repository, lets say you have issue number 7.
* Either fork the repository or add your personal development branch if you have the access rights.
* When your contribution is ready open an *issue* branch with a name like `issue-7-short-descrption`.
* Merge the code with parts you want to contribute to this *issue* branch. It should not have to many commits. You may use [git-cherrypick](https://www.git-scm.com/docs/git-cherry-pick/) to select commits or [git-merge-squash](https://git-scm.com/docs/git-merge#git-merge---squash) to reduce all commits to a single one.
* Provide a pull-request (PR) with a reference to your ticket. 
* Ask for review.
* When the review process has finished the PR will be merged. By using `fix #7` in the merge comment the issue gets closed automatically.
* Thanks :)

## Release Cycle

## Links

* [PyWPS Developers Guide](http://pywps.readthedocs.io/en/master/development.html)
