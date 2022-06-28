Currently, we have a way to customize service before running kas-installer as described [here](https://github.com/bf2fc6cc711aee1a0c2a/kas-installer#service-customization). In this wiki, we'll introduce a way to change the `REGISTERED_USERS_PER_ORGANISATION` setting after deployment with kas-installer.

1. edit the kas-fleet-manager-allowed-users-config yaml, find `registered_users_per_organisation`, and update it because it carries the config to fleet managaer
```
oc edit cm -n kas-fleet-manager-xxxxx kas-fleet-manager-allowed-users-config
```

2. restart fleet manager pod
```
oc delete -n kas-fleet-manager-xxxxx kas-fleet-manager-xxx-xx
```


