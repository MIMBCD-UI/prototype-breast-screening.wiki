<table>
  <tr>
    <th rowspan="2">Environment</th>
    <th colspan="2">Server</th>
    <th colspan="2">Hostname</th>
    <th colspan="2">Port</th>
    <th rowspan="2">Listen</th>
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
    <td>8042</td>
    <td>8080</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>dev</td>
    <td>cromo</td>
    <td>cromo</td>
    <td>10.0.1.23</td>
    <td>10.0.1.23</td>
    <td>8044</td>
    <td>8084</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>internal</td>
    <td>companhia</td>
    <td>companhia</td>
    <td>10.0.2.72</td>
    <td>10.0.2.72</td>
    <td>8042</td>
    <td>8082</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>integration</td>
    <td>companhia</td>
    <td>cromo</td>
    <td>10.0.2.72</td>
    <td>10.0.1.23</td>
    <td>8043</td>
    <td>8081</td>
    <td>82</td>
  </tr>
  <tr>
    <td>stage</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>test</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>prod</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
  </tr>
</table>



<table>
  <tr>
    <th rowspan="2">Environment</th>
    <th colspan="2">Server</th>
    <th colspan="2">Hostname</th>
    <th colspan="2">Port</th>
    <th rowspan="2">Listen</th>
    <th colspan="2">Path</th>
  </tr>
  <tr>
    <td>DICOM</td>
    <td>Main</td>
    <td>DICOM</td>
    <td>Main</td>
    <td>DICOM</td>
    <td>Main</td>
    <td>DICOM</td>
    <td>MAIN</td>
  </tr>
  <tr>
    <td>local</td>
    <td>local</td>
    <td>local</td>
    <td>localhost</td>
    <td>localhost</td>
    <td>8042</td>
    <td>8080</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>dev</td>
    <td>cromo</td>
    <td>cromo</td>
    <td>10.0.1.23</td>
    <td>10.0.1.23</td>
    <td>8044</td>
    <td>8084</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>internal</td>
    <td>companhia</td>
    <td>companhia</td>
    <td>10.0.2.72</td>
    <td>10.0.2.72</td>
    <td>8042</td>
    <td>8082</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>integration</td>
    <td>companhia</td>
    <td>cromo</td>
    <td>10.0.2.72</td>
    <td>10.0.1.23</td>
    <td>8043</td>
    <td>8081</td>
    <td>82</td>
    <td>/dicom-server/</td>
    <td>/main/</td>
  </tr>
  <tr>
    <td>stage</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>test</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
  </tr>
  <tr>
    <td>prod</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
    <td>NA</td>
  </tr>
</table>




Our **Deployment Servers** infrastructure is a collection of configured clusters, servers, and middleware that collaborate to provide hosting of our several modules, testing and production scenes. Deployment servers vary significantly, but, broadly, the tiers are bookended by starting at local (`local`), development (`dev`), internal (`internal`) or integration (`integration`) and ending at stage (`stage`), test (`test`) or production (`prod`). A common 4-tier architecture is: (i) development; (ii) testing; (iii) staging; or (iv) production. However, we are using a more extended architecture from the common deploy architecture. Further information regarding our several [Deployment Environments](https://github.com/MIMBCD-UI/prototype-breast-screening/wiki/Deployment-Environments) is detailed.

<img src="https://blog.erguotou.me/images/ci/flow.png">

# Introduction

Integration means that part of the server's software is delivered to the source as a whole, in order to discover the problems of development as early as possible: deployment is the delivery of code as soon as possible to the operational development/testing servers for early testing. Delivery means that the source is delivered to the stakeholder as soon as possible. In order to find out early issues in the production environment.

If we wait until all things have been completed before we deliver them to the next link, all the problems will only erupt at the end and the cost of the solution will be enormous or even impossible to solve.  The so-called continuation, that is, each completed a complete part, delivered to the next link, found that the problem can be adjusted immediately. The problem is not amplified to other parts and the following links. To better understand the definitions of [Deployment Environment](https://en.wikipedia.org/wiki/Deployment_environment) follow the article on [Wikipedia](https://en.wikipedia.org/).

# Information

<table><tr><th rowspan="2">Environment</th><th colspan="2">Server</th><th colspan="2">Hostname</th><th colspan="2">Port</th></tr><tr><td>DICOM</td><td>Main</td><td>DICOM</td><td>Main</td><td>DICOM</td><td>Main</td></tr><tr><td>local</td><td>local</td><td>local</td><td>localhost</td><td>localhost</td><td>8042</td><td>8080</td></tr><tr><td>dev</td><td>cromo</td><td>cromo</td><td>10.0.1.23</td><td>10.0.1.23</td><td>8044</td><td>8084</td></tr><tr><td>internal</td><td>companhia</td><td>companhia</td><td>10.0.2.72</td><td>10.0.2.72</td><td>8042</td><td>8082</td></tr><tr><td>integration</td><td>companhia</td><td>cromo</td><td>10.0.2.72</td><td>10.0.1.23</td><td>82</td><td>8081</td></tr><tr><td>stage</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr><tr><td>test</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr><tr><td>prod</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td></tr></table>

<table><tr><th rowspan="2">Environment</th><th colspan="2">Server</th><th colspan="2">Hostname</th><th colspan="2">Port</th><th colspan="2">Suffix</th><th>Service<br>Protocol</th></tr><tr><td>DICOM</td><td>Main</td><td>DICOM</td><td>Main</td><td>DICOM</td><td>Main</td><td>DICOM</td><td>Main</td><td></td></tr><tr><td>local</td><td>local</td><td>local</td><td>localhost</td><td>localhost</td><td>8042</td><td>8080</td><td>/</td><td>/</td><td>wadouri</td></tr><tr><td>dev</td><td>cromo</td><td>cromo</td><td>10.0.1.23</td><td>10.0.1.23</td><td>8044</td><td>8084</td><td>/</td><td>/</td><td>wadouri</td></tr><tr><td>internal</td><td>companhia</td><td>companhia</td><td>10.0.2.72</td><td>10.0.2.72</td><td>8042</td><td>8082</td><td>/</td><td>/</td><td>wadouri</td></tr><tr><td>integration</td><td>companhia</td><td>cromo</td><td>10.0.2.72</td><td>10.0.1.23</td><td>82</td><td>8081</td><td>/integration/dicom-server/orthanc/</td><td>/</td><td>wadouri</td></tr><tr><td>stage</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>wadouri</td></tr><tr><td>test</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>wadouri</td></tr><tr><td>prod</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>NA</td><td>wadouri</td></tr></table>