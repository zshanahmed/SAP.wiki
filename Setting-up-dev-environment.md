The text highlighted in _italics_ are the only things that you need to run to have your dev environment setup 

 
 

_git clone https://github.com/UIOWAjohnsonhj/001_SEP2021.git _

 
 

_cd 001_SEP2021/ _

 
 

# To start your virtual environment and get into it (You can learn more about virtual environment here: [venv](https://docs.python.org/3/library/venv.html#:~:text=A%20virtual%20environment%20is%20a,part%20of%20your%20operating%20system.)) 

If you are using python3:  

* _python3 -m venv venv  _

* _source venv/bin/activate _

 
 

If you are using Python2:  

* _python -m venv venv _

* _source venv/bin/activate _

 
 
 
 

# Install the packages needed for the app (Make sure to add any new python packages that you might install for the project to this requirements file - requirements.txt) 

_pip install -r requirements.txt _

 
 
 

# Run Django migrations - These just create the tables in your database that are already present in the models.py. Have these tables for now. Will be useful to see how django functions and how to test code 

_python manage.py migrate _

 
 
 

# Create Django superuser (follow prompts) 

_python manage.py createsuperuser _

# This command will prompt you for a username, email and password. Let’s all use a common username and password. In that way our test script can just test the login functionality of this common username and password. You don’t have to specify anything for email. 

**(I’ve sent you the username and password on whatsapp) **

 
 
 

# Run the dev server 

_python manage.py runserver _

 
 

You can see the demo django application running on http://localhost:8000/ 

 
 