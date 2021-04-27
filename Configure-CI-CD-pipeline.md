### Reference
- https://azure.github.io/AppService/2020/12/11/cicd-for-python-apps.html

Install az if not already using `brew update && brew install azure-cli`

**Login to Azure on the terminal using the command**
- az login

**Create "Service Principal"**
* Format: 
> > az ad sp create-for-rbac --name "{sp-name}" --sdk-auth --role contributor \
    --scopes /subscriptions/{subscription-id}/resourceGroups/{resource-group}/providers/Microsoft.Web/sites/{app-name}
* Actual command for iba application: 
> > az ad sp create-for-rbac --name "sep-iba-sp" --sdk-auth --role contributor \
   --scopes /subscriptions/e2b759fd-8794-4f44-b4b1-03d3be682127/resourceGroups/DjangoPostgres-Tutorial-rg/providers/Microsoft.Web/sites/sep-iba-team1

**Store the generated json output in Github secrets**
> Copy the terminal output from the previous command -> Go to Github repo -> Navigate to settings tab -> On the left pane, select Secrets -> Click on the "New repository secret" button -> Name of the key: AZURE_SERVICE_PRINCIPAL and the value: paste the copied terminal output

**Change the name of the app in pipeline script**
> Open the pipeline script ".github/workflows/build_and_deploy.yaml", set the WEB_APP_NAME to the name of the Azure webapp you had created (in our case it's "sep-iba-team1")

**Other keys we need for the pipeline script**
> Azure blob storage account key that you generated from here https://github.com/UIOWAjohnsonhj/001_SEP2021/wiki/Steps-to-create-Azure-Blob-Storage-Account
> Sendgrid api key that you generated from here https://github.com/UIOWAjohnsonhj/001_SEP2021/wiki/Email-Integration-with-Sendgrid
