### Please follow these steps to check if email integration work correctly on your machine.

1) `git checkout email_integration-nam`
2) Create environment variable called `SENDGRID_API_KEY` which stores the API key (please look for it in MS Teams chat). Please note that the key's name should be consistent across development and production server, which is `SENDGRID_API_KEY`, otherwise unit tests that uses the key will fail. This step is succeeded if `os.environ.get('SENDGRID_API_KEY')` returns the correct value.
3) Open `send_email_sample.py`, which locates in project directory. This is the minimal needed code when you need to send an email with a sender's identity, email's title and body.
4) In `send_email_sample.py`, change `to_emails=` to your own email address so that you can check whether or not the integration works.
5) Run the code without error. 
6) Check your inbox to see if you receive the email.


### List of Verified Senders
Sendgrid can only send emails on behalf of **verified** senders. Make sure that the `from_email=` field is one of the below addresses
- team1sep@hotmail.com
- iba@uiowa.edu (to be added)