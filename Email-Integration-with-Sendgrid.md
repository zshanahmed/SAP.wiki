### Please follow these steps to check if email integration work correctly on your machine.

1) `git checkout email_integration-nam`
2) Create environment variable called `SENDGRID_API_KEY` which stores the API key (please look for it in MS Teams chat). Please note that the key's name should be consistent across development and production server, which is `SENDGRID_API_KEY`, otherwise unit tests that uses the key will fail. This step is succeeded if `os.environ.get('SENDGRID_API_KEY')` returns the correct value.
3) Open `send_email_sample.py`, which locates in project directory. This is the minimal needed code when you need to send an email with a sender's identity, email's title and body.
4) In `send_email_sample.py`, change `to_emails=` to your own email address so that you can check whether or not the integration works.
5) Run the code without error. 
6) Check your inbox to see if you receive the email.


### List of Verified Senders
Sendgrid can only send emails on behalf of **verified** senders. Make sure that the `from_email=` field has one of the below addresses
- team1sep@hotmail.com
- iba@uiowa.edu 

### Issue you might face for higher version of Python
This issue might appear for latest versions of python if you run ```python send_email_sample.py```
```
urllib.error.URLError: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1049)>
```

**Solution**:
**If you are using Mac OS**
1. Go to Applications
2. Go to Python folder
3. Click on Install Certificates.command 

### Note
We are currenly using the free plan, which allows to send 100 emails per day. When this limit is reached, attempting to send emails will result in `HTTP 401 Unauthorized` error.