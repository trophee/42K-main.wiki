# Facebook

1. App: 42K
1. Test App 1: 42K-STAGE (for staging development)
1. Test App 2: 42K-TEST (for test and local)

* https://developers.facebook.com/apps/1582734425306832/dashboard/

## Settings

|App|42K|42K-STAGE|42K-TEST|
|---|---|---------|-------|
|ID|1582734425306832|1588869794693295|1586347994945475|
|SecretKey||06**|9f**|
|Domains|www.42-k.com|stage.42-k.com|test.42-k.com and localhost|

Other settings?

### Security
* Secret key in data-base, not encrypted ==> New version of library? 
* Accessible from admin console ==> Hide (only set, not read)


### Test Apps for development: not working for localhost:8000
* https://developers.facebook.com/docs/apps/test-apps

* add dev.42-k.com into etc/hosts files: `127.0.0.1 dev.42-k.com`
* create test app in developer Facebook
* add address in app domain


