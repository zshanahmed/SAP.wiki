Jenkins

Steps to integrate Jenkins
* Jenkins is a server and needs a machine to run. It is NOT A SAAS OR PAAS
* Create a VM on Azure and install Jenkins and the required plugins
* https://docs.microsoft.com/en-us/azure/developer/jenkins/configure-on-linux-vm
* Make sure to install Azure App Services plugin and git plugin
* https://plugins.jenkins.io/azure-app-service/
* Add git credentials to Jenkins by navigating to Manage Jenkins -> Manage Credentials -> global -> Add credential 
* https://shreyaklexheal.medium.com/integrate-jenkins-with-github-private-repo-8fb335494f7e
* https://shreyaklexheal.medium.com/integrate-jenkins-with-github-public-repo-5d0da3320ba8
* We will use github webhooks to trigger a build and deploy pipeline on Jenkins
* github webhooks are available under settings in your project repository
* Now create Service Principal for the Azure App you want to deploy 
* https://docs.microsoft.com/en-us/azure/active-directory/develop/howto-create-service-principal-portal
* Add the generated credentials to Jenkins (Similar to how you added github credentials). Follow steps given here https://plugins.jenkins.io/azure-app-service/
* Now from one end github is linked to Jenkins and from the other end Azure is linked to Jenkins
* Now setup CI as shown in the following link
* https://medium.com/@mondaini/assembling-a-continuous-integration-service-for-a-django-project-on-jenkins-5f979d4c4184
* Checkout “Deploy to Web App using File Upload” section of https://plugins.jenkins.io/azure-app-service/ to ensure that the code is deployed to azure directly from Jenkins

Useful links
* https://www.codementor.io/@vahiwe/build-a-django-ci-cd-pipeline-using-jenkins-1avemkw6hq https://github.com/vahiwe/Django-CI-CD-Pipeline
* https://rahmonov.me/posts/continuous-integration-and-continous-deployment-for-django-app-with-jenkins/ https://github.com/rahmonov/djtrump
