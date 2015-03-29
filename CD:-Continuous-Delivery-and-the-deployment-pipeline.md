# Continuous Delivery: The deployment Pipeline

1. Repository: GitHub
 - Branch: master (or production, staging)
 - Branch: `feature/`_`name`_ or `bug/`_`name`_
1. Pipeline: CodeShip 
 - Build: 
 - Test: Run unittest
 - Deploy: Copy to S3, deploy on EB
1. Production server: AWS Elastic Beanstalk


## CodeShip
www.codeship.com

* Linked with GitHub
* Configure S3: Bucket access

> {
>   "Id": "Policy1427260807869",
>   "Statement": [
>     {
>       "Sid": "Stmt1427259372972",
>       "Action": [
>         "s3:PutObject"
>       ],
>       "Effect": "Allow",
>       "Resource": "arn:aws:s3:::42k-codeship/*",
>       "Principal": {
>         "AWS": [
>           "arn:aws:iam::522415627570:user/codeship"
>         ]
>       }
>     }
>   ]
> }

* Configure EB Access




## Articles
* Immutable infrastructures: http://blog.codeship.com/immutable-infrastructure/
* Backwards compatibility

Zero downtime deployments ??
* http://blog.codeship.com/zero-downtime-deployment/
* http://www.hudku.com/blog/demystified-zero-downtime-with-amazon/
* http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.CNAMESwap.html


http://scottchacon.com/2011/08/31/github-flow.html
http://blog.codeship.com/github-code-review/