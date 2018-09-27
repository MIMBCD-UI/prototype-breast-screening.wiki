Our **Deployment Servers** infrastructure is a collection of configured clusters, servers, and middleware that collaborate to provide hosting of our several modules, testing and production scenes. Deployment servers vary significantly, but, broadly, the tiers are bookended by starting at local (`local`), development (`dev`), internal (`internal`) or integration (`integration`) and ending at stage (`stage`), test (`test`) or production (`prod`). A common 4-tier architecture is: (i) development; (ii) testing; (iii) staging; or (iv) production. However, we are using a more extended architecture from the common deploy architecture. Further information regarding our several [Deployment Environments](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment-Environments) is detailed.

<img src="https://github.com/MIMBCD-UI/meta/blob/master/assets/deployment_environments_manager_diagram.png?raw=true">

# Introduction

Integration means that part of the server's software is delivered to the source as a whole, in order to discover the problems of development as early as possible: deployment is the delivery of code as soon as possible to the operational development/testing servers for early testing. Delivery means that the source is delivered to the stakeholder as soon as possible. In order to find out early issues in the production environment.

If we wait until all things have been completed before we deliver them to the next link, all the problems will only erupt at the end and the cost of the solution will be enormous or even impossible to solve.  The so-called continuation, that is, each completed a complete part, delivered to the next link, found that the problem can be adjusted immediately. The problem is not amplified to other parts and the following links. To better understand the definitions of [Deployment Environment](https://en.wikipedia.org/wiki/Deployment_environment) follow the article on [Wikipedia](https://en.wikipedia.org/).

# Information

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