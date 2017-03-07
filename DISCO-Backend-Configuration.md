# Overview
The configuration of DISCO happens in one single file, sm.cfg. Most configurations can remain as they are, 

## sm.cfg
The provided sm.cfg file is show in this paragraph (without comments). The individual parameters to be changed will be explained after it.
```
[general]
log_file=sm.log
manager=openstack

[service_manager]
manifest=/home/ubuntu/disco/etc/service_manifest.json
design_uri=https://keystone.cloud.switch.ch:5000/v2.0

[service_manager_admin]
register_service=False
service_token=<keystone token>
service_tenant_name=<keystone tenant>

[disco]
framework_directory=/home/ubuntu/disco/sm/managers/data
```

sm.cfg is partitioned into 4 sections: `[general]`,`[service_manager]`,`[service_manager_admin]` and `[disco]`. The most important ones are the second and the fourth. Still, all of them should be explained.

## general
In the general section, basic settings for the Service Manager are declared such as the log file or the type of Service Manager to start.

The setting `log_file` defines the path to the log file where logging should take place. If the path is given as a relative path, the origin is taken as the DISCO main directory.

`manager` is an information for Hurtle which type of Service Manager should be used for this service. In this case, only the openstack service manager is provided within this repository so no need to change anything at this point.

## service_manager