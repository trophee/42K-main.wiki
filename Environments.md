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

### Set-up ?
* In setting.py: 

> if os.environ.get('ENV_NAME') == "PROD":

>     DEBUG = False

> else:

>     DEBUG = True