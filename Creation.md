When DISCO Backend is up and running, a new cluster can be deployed with a HTTP POST request:

```
curl -v -X POST http://127.0.0.1:8888/disco/ \
-H 'Category: disco; scheme="http://schemas.cloudcomplab.ch/occi/sm#"; class="kind";' \
-H 'Content-type: text/occi' \
-H 'X-Tenant-Name: $OS_TENANT_NAME' \
-H "X-Auth-Token: $TOKEN" \
-H 'X-OCCI-Attribute: '\
  'icclab.disco.components.heat.networkname="<name of the network to be created for the cluster>",'\
  'icclab.disco.components.heat.externalnetworkname="<name of the external network>",'\
  'icclab.disco.components.heat.masterimage="<ID of master image>",'\
  'icclab.disco.components.heat.slaveimage="<ID of slave image>",'\
  'icclab.disco.components.heat.masterflavor="<ID of master's flavor>",'\
  'icclab.disco.components.heat.slaveflavor="<ID of slave's flavor>",'\
  'icclab.disco.components.heat.slavecount="<amount of slaves to be deployed>",'\
  'icclab.disco.deployer.username="$OS_USERNAME",'\
  'icclab.disco.deployer.password="$OS_PASSWORD",'\
  'icclab.disco.deployer.region="$OS_REGION_NAME",'\
  'icclab.disco.dependencies.inject="<components to deploy as a Python dictionary>"'
```

This is the most basic command to deploy a new distributed computing cluster with DISCO backend. The parameters are split in two parts: one part is the data for Hurtle, the other part for the DISCO backend.

## Hurtle
The first header, `Category`, specifies which service should be started. This is `disco` in the current case.

The header `Content-type` specifies how the data for DISCO is encoded. `text/occi` is the most human-readable way to go.

Headers `X-Tenant-Name` and `X-Auth-Token` are OpenStack specific: they specify which tenant Hurtle (and consequently also DISCO) should connect to; the token itself is linked to the accessing user.

Header `X-OCCI-Attribute` takes the parameters for DISCO finally. They are explained in the next section.

## DISCO Backend