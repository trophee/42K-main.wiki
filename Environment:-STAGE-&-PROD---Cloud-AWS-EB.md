# How to deploy the app on AWS EB

## Create a source bundle for EB

???

## Set up EB (first time)
Log-in to AWS admin console. Then go to Elastic Beanstalk.
EB is composed of `Applications` (42k), composed of `Environments` (dev, prod..).

Create `New environment`
* Choose: `Web server environment > Create web server`

Set `Permissions`
* Choose a profile name: `aws-elastickbeanstalk-ec2-role (default)` (??)

Select the `Environment type`
* Predefined configuration: `Python`
* Type: `Single instance` (for dev) and `Load balancing, auto scaling` (for prod)

Application version
* Select: `upload your own` and `choose file`. Browse for the source Bundle

Environment information
* Input `Environment name`, `URL` and `description`

Additional resources
* Create an RDS DB instance: Yes

Configuration details
* `instance type` = `t1.micro` (smallest instance for dev)
* `EC2 key pair` = 42k ????? 
* `email address` = `aws@42k.photos` (for notification)

Root volume (boot device) ???

Specify `Environment tags` ???

`RDS configuration`: See next section

Review and click `launch`


## Set up RDB

* Snapshot: Select one
* DB engine: `postgres` [engine version 9.3] !! ERROR
* Instance class: `db.t1.micro` (smallest)
* Allocation storage: `5 GB` (min)
* Username: `master`
* Password: `???`
* Retention setting: `create snapshot`
* Availability: `Single availability zone`

## Static files bucket

## Photos bucket


## Deploy to EB
as dev

### Make production version
switch
load balancing
instance type 
..

## Take DB snapshot
Automatically / Just before deployment


# Password and Key management
How keys are handled (for dev and prod)
