# Managing OSD clusters 

## Creating
Cluster definition:
```json
{
  "display_name": "<NAME>",
  "ccs": {
    "enabled": true
  },
  "aws": {
    "access_key_id": "<ACCESS_KEY>",
    "secret_access_key": "<SECRET_KEY>",
    "account_id": "<ACCOUNT_ID>"
  },
  "managed": true,
  "multi_az": true,
  "name": "<NAME>",
  "nodes": {
    "compute": 6,
    "compute_machine_type": {
      "id": "m5.2xlarge"
    }
  },
  "region": {
    "id": "us-east-1"
  },
  "expiration_timestamp": "<NOW -> End of working week>",
  "api": {
    "listening": "external"
  }
}
```
The expiry time stamp is an ISO 8601 timestamp at second precision. So when provisioning on a Monday morning I do
```sh
SOURCE_JSON=ocm/cluster.json \
DESTINATION_JSON=${SOURCE_JSON} \ 
jq ".expiration_timestamp = \"$(date --iso-8601=seconds -d '+4 days')\"" ${SOURCE_JSON} > "${tmp}" && mv ${tmp} ${DESTINATION_JSON}
```

* [delorean](https://github.com/integr8ly/delorean) 
`make ocm/cluster/create`
* ocm
`ocm post /api/clusters_mgmt/v1/clusters --body=cluster.json`

## hibernating
`ocm hibernate cluster <CLUSTER_NAME|CLUSTER_ID>`

Please remember to hibernate your own cluster after you log off, to avoid it keeping charging us while you're not using it.

## resuming
`ocm resume cluster <CLUSTER_NAME|CLUSTER_ID>`

The strimzi & fleet shard operators often exhibit issues after the cluster is resumed. If you see issues after resuming, restart the the operator pods.  