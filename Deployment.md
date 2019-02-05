# Deployment Environments

Before getting into the [Deployment Environment](https://en.wikipedia.org/wiki/Deployment_environment), itself, we first have to understand the definition of [Deployment](https://en.wikipedia.org/wiki/Software_deployment). A [Deployment](https://en.wikipedia.org/wiki/Software_deployment) is defined in our project as follows.

Twofold list of our [Deployment](https://en.wikipedia.org/wiki/Software_deployment) definition:

1. The set of repeatable, quantifiable and measurable activities that are performed within a specific operating [Environment](https://en.wikipedia.org/wiki/Software_environment) to successfully construct, deliver, and prepare a versioned of the project, so that we can deliver an [Environment](https://en.wikipedia.org/wiki/Software_environment) for test or use by its targeted [Stakeholders](https://en.wikipedia.org/wiki/Project_stakeholder) or [End Users](https://en.wikipedia.org/wiki/End_user), in our case, the last are Clinicians.

2. The logistical act of testing, delivering or releasing a [Release](https://github.com/MIMBCD-UI/prototype-breast-screening/releases) to targeted [Stakeholders](https://en.wikipedia.org/wiki/Project_stakeholder) or [End Users](https://en.wikipedia.org/wiki/End_user) in a specific [Environment](https://en.wikipedia.org/wiki/Software_environment).

## Tiers

Our finely-divided list of tiers:

| Environment Tier   | Description                                                                              |
|--------------------|------------------------------------------------------------------------------------------|
| Local              | Developer's desktop/workstation.                                                         |
| Dev                | Development ([sandbox](https://en.wikipedia.org/wiki/Sandbox_(software_development))) server. This is where unit testing is performed by the developer.                                               |
| Internal           | Internal server testing. This is where internal testing is performed by the developer to garatee security of the tests since in this server there is no away to enter from outside.                      |
| Integration        | [CI](https://en.wikipedia.org/wiki/Continuous_integration) build target, or for research and developer team testing of side effects between two different servers communicating each other.              |
| Stage              | This is the stage where interface testing is performed with the Research Team ([Stakeholders](https://en.wikipedia.org/wiki/Project_stakeholder)). It is called a pre-user testing environment to test with the Research Team. Research team make sure that the new code will not have any impact on the existing functionality and they test major functionalities of the system once after deploying the new code in their respective environment.                                                                                         |
| Test               | This is the stage where interface testing is performed with the [End Users](https://en.wikipedia.org/wiki/End_user). It is called a user testing environment to test with the [End Users](https://en.wikipedia.org/wiki/End_user). [End Users](https://en.wikipedia.org/wiki/End_user) make sure that the new features are well integrated on the interface.                                                              |
| Production         | The production environment is the environment where users directly interact with.        |

While the actual frequency of [Deployments](https://en.wikipedia.org/wiki/Software_deployment) by [Environment](https://en.wikipedia.org/wiki/Software_environment) may differ for different stages of the project, the following graph, shows an interesting pattern of our source. We use a [Deployment Server](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment-Servers) to distribute content and configurations per each [Deployment Environment](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment-Environments), grouped into server classes. Our [Deployment Environment](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment-Environments) can be full-fledged [Environments](https://en.wikipedia.org/wiki/Software_environment) or they can be just simple groups of configurations.

<img src="https://github.com/MIMBCD-UI/prototype-breast-screening/blob/master/assets/mimbcd-ui_deployment_environemnts.png?raw=true">