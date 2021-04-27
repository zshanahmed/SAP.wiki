## References
* https://docs.microsoft.com/en-us/azure/app-service/tutorial-python-postgresql-app?tabs=bash%2Cclone


## Steps (Mac terminal)
* Install az if not already using `brew update && brew install azure-cli`


`az login `


`cd django_app` (cd into your django app repository)


`az extension add --name db-up` (install db-up extension)




* Create the postgres service on azure using the following command

`az postgres up --resource-group DjangoPostgres-tutorial-rg --location centralus --sku-name B_Gen5_1 --server-name septeam1 --database-name pollsdb --admin-user septeam1 --admin-password _somepassword_ --ssl-enforcement Disabled`

Note down the host, username and password generated in a temporary file
 
* create azure app using the following command (Before that, in the terminal, make sure you're in the 001_SEP2021 repository (GitHub repo) folder that contains the app code.)

`az webapp up --resource-group DjangoPostgres-tutorial-rg --location westus2 --sku F1 --name sep-iba-team1`

The app name is “sep-team1-iba”
‘F1’ stands for free plan, use ‘B1’ for basic plan. B1 is a paid plan
 
* Connect the app with the postgres database

`az webapp config appsettings set --settings DBHOST="septeam1" DBNAME="pollsdb" DBUSER="<postgres username generated in previous step>>" DBPASS="<postgres password generated in previous step>"`

ONE COMMON MISTAKE THAT I MADE IS SPECIFY DB_USER as “prizePudding5@septeam1” which is INCORRECT. DB_USER should only be “prizePudding5”


az webapp config appsettings set --settings DBHOST="septeam1" DBNAME="pollsdb" DBUSER=”prizePudding5” DBPASS=”_somepassword_”


* Go to the following url in the browser to login to the server and run the follwoing commands

https://_**your-app-name**_.scm.azurewebsites.net/webssh/host

https://sep-iba-team1.azurewebsites.net/

## Run the following commands in the shell window on the browser
 
* Change to the app folder
cd $APP_PATH


* Activate the venv

`source /antenv/bin/activate`


* Install requirements

`pip install -r requirements.txt`


* Run database migrations

`python manage.py migrate`


* Create the super user (follow prompts)

`python manage.py createsuperuser`
 
* The website should run on the browser

http://_app-name_.azurewebsites.net

https://sep-iba-team1.azurewebsites.net/
