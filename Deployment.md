Deployment is the definition of all activities that make a system available for use. The present information will describe our deployment organization concerning this repository. Also important to follow, more information is available on both [`deployer`](https://github.com/MIMBCD-UI/deployer) and [`env-files`](https://github.com/MIMBCD-UI/env-files) repositories.

# Index

- [Deployment Servers](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#Deployment-Servers-)

  - [Introduction](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#Introduction-)

  - [Information](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#Information-)

- [Deployment Environments](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#Deployment-Environments-)

  - [Tiers](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#Tiers-)

# Deployment Servers [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#index)

Our **Deployment Servers** infrastructure is a collection of configured clusters, servers, and middleware that collaborate to provide hosting of our several modules, testing and production scenes. Deployment servers vary significantly, but, broadly, the tiers are bookended by starting at local (`local`), development (`dev`), internal (`internal`) or integration (`integration`) and ending at stage (`stage`), test (`test`) or production (`prod`). A common 4-tier architecture is: (i) development; (ii) testing; (iii) staging; or (iv) production. However, we are using a more extended architecture from the common deploy architecture. Further information regarding our several [Deployment Environments](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment-Environments) is detailed.

<img src="https://github.com/MIMBCD-UI/meta/blob/master/assets/deployment_environments_manager_diagram.png?raw=true">

## Introduction [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#index)

Integration means that part of the server's software is delivered to the source as a whole, in order to discover the problems of development as early as possible: deployment is the delivery of code as soon as possible to the operational development/testing servers for early testing. Delivery means that the source is delivered to the stakeholder as soon as possible. In order to find out early issues in the production environment.

If we wait until all things have been completed before we deliver them to the next link, all the problems will only erupt at the end and the cost of the solution will be enormous or even impossible to solve.  The so-called continuation, that is, each completed a complete part, delivered to the next link, found that the problem can be adjusted immediately. The problem is not amplified to other parts and the following links. To better understand the definitions of [Deployment Environment](https://en.wikipedia.org/wiki/Deployment_environment) follow the article on [Wikipedia](https://en.wikipedia.org/).

## Information [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#index)

<table>
  <tr>
    <th rowspan="2">Env</th>
    <th colspan="2">Server</th>
    <th colspan="2">Hostname</th>
    <th colspan="2">Port</th>
    <th rowspan="2">From</th>
  </tr>
  <tr>
    <td>DICOM</td>
    <td>Main</td>
    <td>DICOM</td>
    <td>Main</td>
    <td>DICOM</td>
    <td>Main</td>
  </tr>
  <tr>
    <td>local</td>
    <td>local</td>
    <td>local</td>
    <td>localhost</td>
    <td>localhost</td>
    <td>8048</td>
    <td>8086</td>
    <td>8148</td>
  </tr>
  <tr>
    <td>dev</td>
    <td>cromo</td>
    <td>cromo</td>
    <td>10.0.1.23</td>
    <td>10.0.1.23</td>
    <td>8045</td>
    <td>8083</td>
    <td>8145</td>
  </tr>
  <tr>
    <td>inter.</td>
    <td>companhia</td>
    <td>companhia</td>
    <td>10.0.2.72</td>
    <td>10.0.2.72</td>
    <td>8047</td>
    <td>8085</td>
    <td>8147</td>
  </tr>
  <tr>
    <td>integ.</td>
    <td>companhia</td>
    <td>cromo</td>
    <td>10.0.2.72</td>
    <td>10.0.1.23</td>
    <td>8046</td>
    <td>8084</td>
    <td>8146</td>
  </tr>
  <tr>
    <td>stage</td>
    <td>cromo</td>
    <td>cromo</td>
    <td>10.0.1.23</td>
    <td>10.0.1.23</td>
    <td>8044</td>
    <td>8082</td>
    <td>8144</td>
  </tr>
  <tr>
    <td>test</td>
    <td>cromo</td>
    <td>cromo</td>
    <td>10.0.1.23</td>
    <td>10.0.1.23</td>
    <td>8043</td>
    <td>8081</td>
    <td>8143</td>
  </tr>
  <tr>
    <td>prod</td>
    <td>cromo</td>
    <td>cromo</td>
    <td>10.0.1.23</td>
    <td>10.0.1.23</td>
    <td>8042</td>
    <td>8088</td>
    <td>8142</td>
  </tr>
</table>

# Deployment Environments [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#index)

Before getting into the [Deployment Environment](https://en.wikipedia.org/wiki/Deployment_environment), itself, we first have to understand the definition of [Deployment](https://en.wikipedia.org/wiki/Software_deployment). A [Deployment](https://en.wikipedia.org/wiki/Software_deployment) is defined in our project as follows.

Twofold list of our [Deployment](https://en.wikipedia.org/wiki/Software_deployment) definition:

1. The set of repeatable, quantifiable and measurable activities that are performed within a specific operating [Environment](https://en.wikipedia.org/wiki/Software_environment) to successfully construct, deliver, and prepare a versioned of the project, so that we can deliver an [Environment](https://en.wikipedia.org/wiki/Software_environment) for test or use by its targeted [Stakeholders](https://en.wikipedia.org/wiki/Project_stakeholder) or [End Users](https://en.wikipedia.org/wiki/End_user), in our case, the last are Clinicians.

2. The logistical act of testing, delivering or releasing a [Release](https://github.com/MIMBCD-UI/prototype-breast-screening/releases) to targeted [Stakeholders](https://en.wikipedia.org/wiki/Project_stakeholder) or [End Users](https://en.wikipedia.org/wiki/End_user) in a specific [Environment](https://en.wikipedia.org/wiki/Software_environment).

## Tiers [&#x2191;](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment#index)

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