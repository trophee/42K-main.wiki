proposal:

# Environments
1. **DEV**: Development, on Local computer, for Dev, Integration, Testing, QA, UAT 
1. **STAGE**: Staging / Pre-production / Acceptance, on AWS EB, for testing deployment, database migration..
1. **PROD**: Production / Live, on AWS EB

### Set-up
### IPs
* DEV: localhost:8000
* STAGE: stage.42-k.com (?) (need to set up subdomain and AWS Route 56 to point to EB instance)
* PROD: www.42-k.com

### Facebook
* DEV: Test App 42K-DEV
* STAGE: Test App 42K-STAGE
* PROD: App (need to apply to change from testing to production)

### Stripe
* DEV and STAGE: Testing
* PROD: Live (need to apply for a verified account)

### Static files
* DEV: ?
* STAGE:
* PROD: S3 bucket, collectstatic (okay)

### DB
* DEV: on Local (okay)
* STAGE: (need to duplicate production DB to stage DB frequently)
* PROD: on AWS RDB (okay)

### Other??