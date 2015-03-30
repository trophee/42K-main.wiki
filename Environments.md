# Environments
1. **DEV**: Development, for Dev, Integration, Testing, QA, UAT 
1. **TEST**: Testing,  for testing deployment, database migration..
1. **STAGE**: Staging / Pre-production / Acceptance, for user acceptance testing
1. **PROD**: for Production

### Summary

| Environment | 1.Development | 2.Test | 3.Staging | 4.Production/live |
|-------------|---------------|--------|-----------|-------------------|
|Machine|Local|AWS EB|AWS EB|AWS EB|AWS EB|
|ENV_NAME|none|TEST|STAGE|PROD| 
|URL|localhost:8000|test.42k.com|stage.42-k.com|www.42-k.com|
|Static files|||S3 bucket, collectstatic|
|DB|Postgres Local (okay)||(need to duplicate production DB to stage DB frequently)|AWS RDB|
|Facebook|42K-DEV||42K-STAGE|42K|
| Stripe|Testing mode|Testing mode|Testing mode|Live Keys (need to apply for a verified account)|
|Other??|||||

### Configuration
#### Environment variables

Standard keys:
* AWS_ACCESS_KEY_ID
* AWS_SECRET_KEY

Customs keys: (done)
* DJANGO_SETTINGS_MODULE (set in .ebextensions/*.config: option_settings) 
* PYTHONPATH (set in .ebextensions/*.config: option_settings) 
* ENV_NAME (= PROD, STAGE or TEST)
* DJANGO_SECRET_KEY 

More to set-up: (not done)
* STRIPE_SECRET_KEY = ? (test or live)
* FACEBOOK_SECRET_KEY = ? (main app or test app's key)



### Set-up ?
* In setting.py: 

> if os.environ.get('ENV_NAME') == "PROD":

>     DEBUG = False

> else:

>     DEBUG = True

### Where to put the secret KEYS?

https://docs.djangoproject.com/en/1.7/ref/settings/
http://stackoverflow.com/questions/14786072/keep-secret-keys-out-with-environment-variables


* SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
* How to generate a secret key: `$ python -c 'import random; import string; print "".join([random.SystemRandom().choice(string.digits + string.letters + string.punctuation) for i in range(100)])'`
