# DNS Configuration

1. Domain registrar: **Namecheap** 
1. DNS: **AWS Route 53**

## Domain registrar
* http://www.namecheap.com, 2-steps verification login.
* Domain: 42-k.com, WhoisGuard enabled, Auto-Renew enabled, Registrar Lock.
* DNS Setup: "Specify Customs DNS Servers (Your own DNS Servers)": 1/ `ns-1047.awsdns-02.org`, 2/ `ns-1943.awsdns-50.co.uk`, 3/ `ns-230.awsdns-28.com`, 4/ `ns-874.awsdns-45.net` [Values from AWS Route 53]
* eMail set-up: Not set up.


## DNS Config
* https://console.aws.amazon.com/route53/

In AWS S3, the bucket named `42-k.com` redirect to `www`: (`Properties > Static website hosting > Redirect all requests to another host name`:  `www.42-k.com`)

In Route 53, Hosted zone: Create a new zone, for the domain name: `42-k.com`.
* Name: **42-k.com**, Type: NS (4 name servers, automatically created. Used in registrar cosn)
* Name: **42-k.com**, Type: SOA (automatically created)

Create new `Record set`:
* Name: **42-k.com**, Type: A, Alias: Yes, Target: `s3-website-ap-southeast-1.amazonaws.com.` (i.e. the bucket endpoint for 42-k.com)
* Name: **www.42-k.com**, Type: CNAME, Alias: No, Value: `42k-PROD.elasticbeanstalk.com` (i.e. the URL of the EB production environment)
* Name: **stage.42-k.com**, Type: CNAME, Alias: No, Value: `42k-STAGE.elasticbeanstalk.com` (i.e. the URL of the EB staging environment)
* Name: **test.42-k.com**, Type: CNAME, Alias: No, Value: `42k-TEST.elasticbeanstalk.com` (i.e. the URL of the EB testing environment)
* Cf: _Environment_ wiki page

Create new `Health Check` on `www.42-k.com:80` (optional)

## CDN Content delivery network
* CloudFront (aws.amazon.com/cloudfront/): Not set up
* Geo restriction (Geoblocking): Not set up