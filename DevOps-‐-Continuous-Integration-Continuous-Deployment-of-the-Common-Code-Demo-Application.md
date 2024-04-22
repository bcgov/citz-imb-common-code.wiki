This document outlines the steps to set up Continuous Integration (CI) and Continuous Deployment (CD) for the [citz-imb-common-code](https://github.com/bcgov/citz-imb-common-code) repository using GitHub Actions.

# Overview

Continuous Integration (CI) involves automatically testing code changes and verifying their correctness as soon as they are pushed to the repository. Continuous Deployment (CD) automates the deployment of code to production or staging environments after passing CI tests.

## Tools Used

* GitHub Actions: For CI/CD workflows.
* Docker: For containerization and environment consistency.
* Node.js and npm: For JavaScript/TypeScript project dependencies and scripts.

## Workflow Steps

**CI Workflow:** Pull requests should be atomic to the piece of functionality being built, but also be specific to either the backend or frontend of application. When Pull Requests are opened against the main branch of this repository, a Github Action will build either the backend or frontend docker image based upon where the diff of the code in the pull request lives. If the image is broken, the Pull Request will be blocked from being merged to the main branch.

If the image is built without issue, the image will be pushed to an image repository (currently BC Gov maintained Artifactory), under the image tag of the Pull Request number. The Wiki page [Image Tags](https://github.com/bcgov/citz-imb-common-code/wiki/Image-tags) will be updated for the API or App under the **Latest Build Image Tag** column with a datetime stamp.

TODO: No static Code Analysis Exists Yet for either the API or APP. 

**CD Workflow:** Once the Pull Request has passed peer review, and the image has been built, tagged and pushed to the image repository, the code can be merged to the main branch. When the merge occurs, a Github Action will fire to deploy the new image into the [baf95e](https://console.apps.silver.devops.gov.bc.ca/topology/ns/baf95e-dev?view=graph) Openshift DEV namespace using a deployment config template (./openshift/templates). The action will check the health status of the new deployment in the namespace, and will fail if the container/pod is not healthy.

To promote an image from the DEV namespace to the TEST namespace, manually trigger the Common COde API/Frontend - Deploy to TEST Github Action. Once manually triggered the Action will ask the user what image tag number you are trying to promote to the TEST environment.

![image](https://github.com/bcgov/citz-imb-common-code/assets/29988052/e518bbeb-52fb-4b43-8feb-4eaa5b0700a6)

Look at the [Image Tags](https://github.com/bcgov/citz-imb-common-code/wiki/Image-tags) table to see what image tag is currently deployed in the DEV environment for either the API or Frontend. Type the number into the field provided and click **Run Workflow**. 

Much like the Deploy to DEV Github Action, the Deploy to TEST Github Action will deploy the specific image provided to the TEST environment using the deployment config template for that object. The exact same workflow exists to promote image tags from TEST to PROD once UAT has been confirmed by the Product Owner

TODO: End to End Test Suites need to Run on the TEST environment before promoting to PROD.


