# DNS

## Config

* S3: Bucket 42-k.com (static websitehosting) Redirect all to --> www.42-k.com
* Route53: 42-k.com A: Alias --> Bucket 42-k.com

* Route53: www.42-k.com --> 42k-PROD.elasticbeanstalk.com
* Route53: stage.42-k.com --> 42k-STAGE.elasticbeanstalk.com

