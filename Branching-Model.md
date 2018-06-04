In this section, we present the development model introducing the [Breast Screening Prototype](https://github.com/MIMBCD-UI/prototype-breast-screening) workflow. At the core, the development model is greatly inspired by existing models out there. We follow the [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/) by [Vincent Driessen](https://nvie.com/about/) that we acknowledge in this section and work.

## Main Branches

The central repo holds two main branches with an infinite lifetime. The two branches are as follows regarding the next figure.

The two main branches are:

- `master`

- `develop`

The `master` branch at **origin** should be familiar to every Git user. Parallel to the `master` branch, another branch exists called the `develop` branch. The following figure reflects this behaviour.

<img src="https://nvie.com/img/main-branches@2x.png">

## Conclusions

While there is nothing really shocking new to this branching model, the “big picture” figure that this post began with has turned out to be tremendously useful in our projects. It forms an elegant mental model that is easy to comprehend and allows team members to develop a shared understanding of the branching and releasing processes.

Our branching model does not address anything new, however, a deep analysis revealed to be useful for our [Breast Screening Prototype](https://github.com/MIMBCD-UI/prototype-breast-screening).