# Use Cases

* As a developer, I want to test Observability changes

# Method

1. Fork https://github.com/bf2fc6cc711aee1a0c2a/observability-resources-mk/
1. Create a branch on your fork for the changes.
1. Override https://github.com/bf2fc6cc711aee1a0c2a/kas-installer/blob/61704211a467053cf41647f5876cb19a9d8c4887/kas-installer-defaults.env#L124 to point at your fork.
1. Deploy kas-install as normal.
1. Patch `observability-stack` to decrease the `resyncPeriod` using command ```oc patch  observabilities.observability.redhat.com observability-stack --type='json' -p='[{"op": "replace", "path": "/spec/resyncPeriod", "value": "60s"}]'```
1. Develop your observability changes locally pushing your changes to your branch

