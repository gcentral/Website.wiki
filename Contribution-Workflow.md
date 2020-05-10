GCentral is open-source, so feel free to fork the project and use it for your own purposes.
If you want to contribute back to GCentral by developing code or fixing bugs, we're tremendously grateful. 

The workflow defined below is there to set everyone's expectations so that we can maintain good standards and facilitate contribution integration in the future released versions.

First, you'll need to [FORK](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) the GCentral repository. When you fork a repository, you have your own copy of the code to play with.

# Following GitFlow
When you contribute to GCentral, please follow a workflow that is compatible with GitFLow.
You can learn about GitFlow on this great [Atlassian GitFlow tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) or read it from the guy that first proposed this [branching model](https://nvie.com/posts/a-successful-git-branching-model/). Those are great reads. 

Second, [create a "feature" branch](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) on your forked repository. You should create your feature branch from the tip of GCentral's "develop" branch. That way, you start from the most recent "approved" code base.

## Make your contributions "atomic".
An atomic contribution is a contribution that changes only one thing at a time. You can make as many contributions as you'd like, but the more concise your proposed changes are, the easier it is to get them reviewed and approved.

The goal is to allow GCentral's core team of developers to perform code reviews and merge the approved contributions so that we can release them quickly.

## I've fixed a bug or implemented a feature. How do I submit my contribution?
You'll be making a [Pull Request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to inform GCentral's core developers team that you wish to merge your contribution into GCentral's repository.

An incoming pull request automatically creates a new issue for the team to review. As part of your pull request, please add comments that describe what bug or feature you've tackled and how you fixed it.

## Code reviews
The next step will be to do a code review on your contribution. If GCentral's dev team accepts it, your contribution will be merged to the development branch. If there are modifications to make to your proposal in order to make it acceptable for merging, the team and the community can all comment and help make it happen. 

If, for some reason, your contribution cannot be accepted, your pull request will be closed without being merged. There are many reasons why this could happen: maybe you've worked on a feature that someone else already solved, or maybe the implementation you are proposing are not scalable or do not meet the community's needs. If that's the case, we hope that GCentral's community and core developers will help you learn and grow as a developer. 

Our [vision](https://www.gcentral.org/about-gcentral) is: 
* To enable the LabVIEW community to make the best version of itself.
* To improve our community's capability by removing barriers to collaboration.

This is a fundamental aspect of GCentral. We hope everyone feels welcome and grows in the process.

## Release
GCentral will be following GitFlow for development and release. As such, you will always find the production version of GCentral's website and indexer in the "master" branch. The latest approved development code will be in the "develop" branch. The develop and master branches could be synchronized, but this is not a certainty. For example, version 1.0 might be running on GCentral's server, but we might have been actively developing version 1.1 for a while, whereas the tip of the develop branch might be several commits ahead of the production code.

When GCentral's core development team will be deploying a new version, it might be in a "beta release" branch for a while if the proposed changes need to be tested before deployment in production.

As a good practice, remember to always develop from the tip of "develop" branch.
