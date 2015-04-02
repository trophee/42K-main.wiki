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
|Static files|Local [1]|42k-static-test|42k-static-stage|42k-static-prod|
|Static files|?|42k-media-test|42k-media-stage|42k-media-prod|
|DB|Postgres Local|Postgres on AWS RDB|AWS RDB|AWS RDB|
|Facebook|42K-DEV||42K-STAGE|42K|
| Stripe|Testing mode|Testing mode|Testing mode|Live mode|
|Other??|||||

* [1] Static files are served locally by django's runserver when DEBUG=True. (not working)
* [1] S3 bucket, collectstatic (not working)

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


#### In `settings.py`
Example:
* SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]

#### KEYS Generation

* To generate a new key: `$ python -c 'import random; import string; print "".join([random.SystemRandom().choice(string.digits + string.letters + string.punctuation) for i in range(100)])'`

#### KEYS Problems

* PAYMENT_VARIANTS (Stripe) secret Key appears in DEBUG infos
* FACEBOOK secret Keys appears in Admin console

### IAM Config
* Console: https://42k.signin.aws.amazon.com/console
* Users: `django`, `42k-codeship`, _dev-name_
* Groups: Developers
* Policies: 42K-S3-DevAndStage (give access to 4 buckets: `42k-static-test`, `42k-static-stage`, `42k-media-test` & `42k-media-stage`)

***

#### Articles

https://docs.djangoproject.com/en/1.7/ref/settings/
http://stackoverflow.com/questions/14786072/keep-secret-keys-out-with-environment-variables