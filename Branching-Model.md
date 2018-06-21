The proposed git branching model to use in the Ocean Protocol technical repositories is **Gitflow**. 
This is still pending to be validated by the team.

**Benefits**:

* Well known branching model by the community
* Works pretty well in small and big projects
* Tools adapted/integrated to this model


# Gitflow Branching Model

Gitflow was first published and made popular by [Vincent Driessen at nvie](http://nvie.com/posts/a-successful-git-branching-model/). Gitflow defines a strict branching model designed around the project release. This provides a robust framework for managing medium size and large projects.  

Gitflow is ideally suited for projects that have a scheduled release cycle. It doesn’t add any new concepts or commands beyond what’s required for the Feature Branch Workflow. Instead, it assigns very specific roles to different branches and defines how and when they should interact. In addition to feature branches, it uses individual branches for preparing, maintaining, and recording releases. Of course, you also get to leverage all the benefits of the Feature Branch Workflow: pull requests, isolated experiments, and more efficient collaboration.

![Gitflow branching model](https://nvie.com/img/git-model@2x.png)

# How it works

## Develop and Master Branches

Instead of a single master branch, this Gitflow uses two branches to record the history of the project. The **master** branch stores the official release history, and the **develop** branch serves as an integration branch for features. It's also convenient to tag all commits in the master branch with a version number.

## Feature Branches

Each new feature should reside in its own branch, which can be pushed to the central repository for backup/collaboration. But, instead of branching off of master, feature branches use develop as their parent branch. When a feature is complete, it gets merged back into develop. Features should never interact directly with master.

## Hotfix Branches

Maintenance or “hotfix” branches are used to quickly patch production releases. Hotfix branches are a lot like release branches and feature branches except they're based on master instead of develop. This is the only branch that should fork directly off of master. As soon as the fix is complete, it should be merged into both master and develop (or the current release branch), and master should be tagged with an updated version number.

Having a dedicated line of development for bug fixes lets your team address issues without interrupting the rest of the workflow or waiting for the next release cycle. You can think of maintenance branches as ad hoc release branches that work directly with master. 

## Overall flow

The overall flow of Gitflow is:

* A develop branch is created from master
* A release branch is created from develop
* Feature branches are created from develop
* When a feature is complete it is merged into the develop branch
* When the release branch is done it is merged into develop and master
* If an issue in master is detected a hotfix branch is created from master
* Once the hotfix is complete it is merged to both develop and master

## Links

https://nvie.com/posts/a-successful-git-branching-model/
https://datasift.github.io/gitflow/IntroducingGitFlow.html
https://blog.axosoft.com/gitflow/

