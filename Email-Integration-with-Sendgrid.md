Please follow these step to check if email integration work correctly on your machine.

### I. Add Sendgrid API key to a .json file
1) Create 



`git checkout email_integration-nam`

- Open `send_email_sample.py`, which locates in project directory. This is the minimal needed code when you need to send an email with a sender's identity, email's title and body.
- In `send_email_sample.py`, change `to_emails=` to your own email address so that you can check whether or not the integration works.
- Run the code without error. 
- Check the inbox of your email address in `to_emails=` to see if you receive the email.
