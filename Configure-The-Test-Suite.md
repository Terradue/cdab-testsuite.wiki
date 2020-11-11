The command line tools rely on a configuration file in YAML format in which information about the various providers is configured. The YAML format is hierarchical and this page will describe each of the nodes for every level.

The software suite contains a [sample configuration file](../blob/master/src/cdab-client/config.sample.yaml) that is ready to use apart from the user credentials which have to be replaced with correct ones.

The following sections explain he configuration which consists of two main nodes:

* [**global**](#global-node): Contains settings that apply globally, over different service providers and test scenarios.
* [**service_providers**](#service-providers-node): Contains a node for each configured Target Site of the benchmark.
* [**data**](#data-node): Contains the [Catalogue Baseline Sets ](Catalogue-Sets.md#Baseline-Sets) definition.

### `global` node

The following settings have a general scope and apply across providers.

* `reference_target_site`: Configuration key of the Target Site used as the reference for the 
* `country_shapefile_path`: Path to the shapefile containing country borders; used for making queries for coutry coverage.

The following settings are related to processing-related test scenarios and apply across providers.

* `docker_config`: Docker configuration file to be used for docker repository connections on virtual machine.
* `connect_retries`: Number of attempts to connect to virtual machines via SSH.
* `connect_interval`: Interval between attempts to connect to virtual machines via SSH (in seconds, fraction also possible).
* `ca_certificate`: An array of optional certificates to be installed on virtual machines used for processing.
* `max_retention_hours`: The number of hours after which previously created virtual machines are considered idle (in case they were not deleted properly during test execution, check takes place before creating a new VM on a service provider).



### `service providers` node

Under this node many different configurations for DIASes or similar providers can be attached. Each of them has a root node that should be named after the provider. Under that root node there are several keys for settings related to that provider.

* `max_catalogue_thread`: Maximum number of thread querying the target catalogue service in parallel.
* `max_download_thread`: Maximum number of thread downloading the target download service in parallel.


* `data`: A node with further settings related to catalogue search and download (see below).
* `compute`: A node with further settings related to remote execution of test scenarios (see below).
* `storage`: A node with further settings related to storage of user-produced data (see below).

The following sections explain the more complex nodes more in detail.


#### `data` node

These settings regard the data offering of each provider. They can be complicated, especially the definition of collections. It is recommeded to use sample configuration file the and adjust only the credentials. These settings are relevant for all scenarios that perform searches or downlooads.

TODO Explain settings

#### `compute` node

These settings configure the processing within the cloud infrastructure of the service providers. They are relevant for TS11, TS12, TS13 and TS15.

* **connector**: The value has to be *openstack* to which it defaults (making it optional in this case).
* **auth_url**: Authentication access point. Obtain value from `auth_url` key in *clouds.yaml*.
* **username**: Cloud username (same username as for access to the OpenStack dashboard).
* **password**: Cloud password (password for user).
* **project_id**: Project ID. Obtain value from `project_id` key in *clouds.yaml*. This setting is optional.
* **project_name**: Project name. Obtain value from `project_name` key in *clouds.yaml*.
* **user_domain_name**: User domain name. Obtain value from `user_domain_name` key in *clouds.yaml*.
* **region_name**: Authentication region name. Obtain value from `region_name` key in *clouds.yaml*. This setting is optional.
* **interface**: Interface. Obtain value from `interface` key in *clouds.yaml*.
* **identity_api_version**: Identity API version, Obtain value from `identity_api_version` key in *clouds.yaml*.
* **volume_api_version**: Volume API version (set value to *2* if version *3* is not supported).
* **key_name**: Name of predefined public key for SSH connection to new virtual machine. On the OpenStack dashboard, key pairs can be created on the OpenStack dashboard and the private key can be downloaded, check under *Compute > Key Pairs*.
* **image_name**: Name of image to be used for new virtual machine. On the OpenStack dashboard, choose from *Compute > Images*.
* **flavor_name**: Name of flavour (hardware characteristics) for new virtual machine. On the OpenStack dashboard, check under *Compute > Instances > Launch Instance > Flavours/Flavors*. The value can also be an array, e.g. *['flavourA', 'flavourB']*
* **network_name**: Name of network to which new virtual machine is connected. On the OpenStack dashboard, check under *Network > Networks*. This setting is optional. The value can also be an array, e.g. *['networkA', 'networkB']*
* **security_group**: Name of security group for new virtual machine (optional; this setting might be necessary in order to permit remote access to virtual machines). On the OpenStack dashboard, check under *Network > Security groups*, if available. This setting is optional.
* **floating_ip**: Explicitly assign floating IP (set this to *True* if public IP addresses are not assigned automatically at the creation of a virtual machine and otherwise to *False*). On the OpenStack dashboard, check under *Network > Floating IPs*, if available.
* **floating_ip_network**: Network from which to assign floating IP. This setting is optional.
* **private_key_file**: Location of the private key file for SSH connections to virtual machine (must correspond to public key in **key_name**).
* **remote_user**: User on virtual machine for SSH connections.
* **use_volume**: Create an external volume for docker image and test execution; this is useful for flavours that have very limited main disk. The size of the additional disk is 20 GB.
* **private_key_file**: Location of the private key file for SSH connections to virtual machine (must correspond to public key in **key_name**).
* **remote_user**: User on virtual machine for SSH connections.
* **download_origin**: Value of the environment variable `DOWNLOAD_ORIGIN` for the Docker image execution on the virtual machine.
* **vm_name**: Preferred name of virtual machines to be created (sequential number is appended).
* **key_name**, **image_name**, **flavor_name**: these are mandatory for all types of providers, but differ among them, see the explanations in the individual sections.
* **cost_monthly**: Monthly cost for VM of specified flavour (instance type or machine type, see sections below). The default is *0*. If there is more than one flavour, the value has to be an array of the same size.
* **cost_hourly**: Hourly cost of VM of specified flavour. The default is *0*. If there is more than one flavour, the value has to be an array of the same size.
* **currency**: Payment currency. The default is *EUR*


#### `storage` node

These settings configure storage access for the service providers. They are relevant for TS07.

TODO Explain settings