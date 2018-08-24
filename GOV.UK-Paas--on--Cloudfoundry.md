**Documentation**
https://docs.cloud.service.gov.uk/#technical-documentation-for-gov-uk-paas

**Users / Accounts**
https://admin.cloud.service.gov.uk/organisations

***
Waves development is set up in the space: `development` and comprises of three apps:
`mca-waves`, `mca-waves-worker` and `mca-waves-scheduler`.

The UI can be seen at: `https://mca-waves.cloudapps.digital/`

## Deployment Overview
Both apps are deployed with the same manifest file, from the command line (within the application) as:
```
cf push
```
Both apps use the same environment variables, to view them:
```
cf env mca-waves
```
They are also bound to the same Postgres service:
``` 
$ cf services
Getting services in org mca-waves-system / space development as toby.privett@mcga.gov.uk...
name                   service    plan                   bound apps                    last operation
pg-waves-development   postgres   tiny-unencrypted-9.5   mca-waves, mca-waves-worker   create succeeded
```
To access a rails console:
```
cf ssh mca-waves -t -c "/tmp/lifecycle/launcher /home/vcap/app 'rails c' ''"
```
To deploy from the cli without a manifest:
```
cf push app-name --no-manifest
```
To run a rake task, eg to reset the database:
```
cf run-task mca-waves "bin/rails db:reset DISABLE_DATABASE_ENVIRONMENT_CHECK=1" --name reset-db
```

## Travis
The user for Travis is `waves.system1@mcga.gov.uk`.
The `travis.yml` file is used to configure deployments.
 
