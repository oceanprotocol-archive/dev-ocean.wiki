The proposed git branching model to use in the Ocean Protocol technical repositories is **Gitflow**. 
This is still pending to be validated by the team.

Benefits:

* Well known branching model by the community
* Works pretty well in small and big projects
* Tools adapted/integrated to this model


# Gitflow Branching Model

Gitflow was first published and made popular by [Vincent Driessen at nvie](http://nvie.com/posts/a-successful-git-branching-model/). Gitflow defines a strict branching model designed around the project release. This provides a robust framework for managing medium size and large projects.  

Gitflow is ideally suited for projects that have a scheduled release cycle. It doesn’t add any new concepts or commands beyond what’s required for the Feature Branch Workflow. Instead, it assigns very specific roles to different branches and defines how and when they should interact. In addition to feature branches, it uses individual branches for preparing, maintaining, and recording releases. Of course, you also get to leverage all the benefits of the Feature Branch Workflow: pull requests, isolated experiments, and more efficient collaboration.

![Gitflow branching model](https://nvie.com/img/git-model@2x.png)

# How it works