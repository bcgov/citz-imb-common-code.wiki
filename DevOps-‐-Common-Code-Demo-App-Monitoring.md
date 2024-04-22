# Overview

Monitoring of the Common Code Demo Application can be found [here](https://app.sysdigcloud.com/#/dashboards/411763?last=3600&scope=kubernetes.namespace.name%20as%20%22Namespace%22%20in%20%3F%28%22baf95e-prod%22%29%20and%20kubernetes.cluster.name%20as%20%22Cluster%22%20in%20%3F%28%22silver%22%29), within the BC Gov maintained instance of SysDig.

## Dashboard

Below is an example of the provided dashboard for CPU Usage vs. Request vs. Limit and Memory Usage vs. Request vs Limit for the pods found in the baf95e namespaces.

![image](https://github.com/bcgov/citz-imb-common-code/assets/29988052/51fb3c8e-29a7-4578-af8b-e659ad84942c)

To change namespace, simply remove the current namespace lists in the **Namespace in** field found at the top of the page, and enter the namespace you wish to see.

Based on these dashboards, there exist 12 alerts for this application. One alert for each the API and Frontend applications for CPU usage and Memory Usage. Alerts for the DEV and TEST environment are listed as Low severity, but alerts for the PROD environment are listed as a high severity.

Alerts will be triggered for CPU usage for the API and Frontend pods if the average % usage for CPU for the live containers (maximum 3) exceeds 80%.

Alerts will be triggered for Memory usage for the API and Frontend pods if the average % usage for memory for the live containers (maximum 3) exceeds 800 MiB.

Alerts, once triggered will show up in the **External: CITZ IMB MVP Common Code** Microsoft Teams Group under the SysDig Alerts channel (see below).

![image](https://github.com/bcgov/citz-imb-common-code/assets/29988052/358caf80-7e82-40bf-b021-f31e81e179c7)

