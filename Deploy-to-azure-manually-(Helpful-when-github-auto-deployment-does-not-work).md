References:
- https://docs.microsoft.com/en-us/azure/developer/javascript/tutorial/tutorial-vscode-azure-cli-node/tutorial-vscode-azure-cli-node-04
- https://docs.microsoft.com/en-us/azure/developer/javascript/tutorial/tutorial-vscode-azure-cli-node/tutorial-vscode-azure-cli-node-06


Steps to install az cli
- Install az if not already using `brew update && brew install azure-cli`

Check if az cli is installed successfully
- `az --version`

Login to azure account
- `az login` (this will open the default browser where you will have to login with your azure creds. Once logged in close the browser tab and return to terminal)
- You should see an output like on your terminal if the login was successful
- [
  {
    "cloudName": "AzureCloud",
    "homeTenantId": "ea***********************",
    "id": "e2******************",
    "isDefault": true,
    "managedByTenants": [],
    "name": "Azure for Students",
    "state": "Enabled",
    "tenantId": "ea****************",
    "user": {
      "name": "team1sep@hotmail.com",
      "type": "user"
    }
  }
]



Clone your git repo (Don’t use the repo you use for development as might have database file, coverage reports and some credential files that are not uploaded to git for a reason)
- `cd ~/Downloads` 
- `git clone _**your git repo**_`
- `cd _**your git repo**_`

Create deployment credentials using the following command
- `az webapp deployment user set --user-name _**someusername**_ --password _**somepassword**_`
- This username and password need not be the same as your azure login credentials. 

Retrieve the git endpoint to which you will have to push the code to by running the following command
- `az webapp deployment source config-local-git --resource-group _**your resource group**_ --name _**Your webapp name**_`
- eg: `az webapp deployment source config-local-git --resource-group DjangoPostgres-tutorial-rg --name sep-iba-team1`

The command will output an endpoint like this 
{
  "url": "https://username@passwordscm.azurewebsites.net/sep-iba-team1.git"
}
the username and pass are same as the one you specified in the previous step

Set a new remote in git using the following url
- git remote add azure `the url generated in the previous step` 

Now push the code to azure
- git push azure `git branch name you want to push to azure`
- Ideally it would be “git push azure master” if you have the code on your master branch on azure webapp

Now you should see your code getting deployed to azure via the terminal
(Creation of virtual env, installing the packages in requirements.txt, etc. will be visible on the terminal)


