**Script Runtime Service for vSphere** installer is a helm chart that includes a few mandatory parameters related to vSphere Registration and several configurable settings with default values. The configurable settings with default values are part of the included [helm values](https://helm.sh/docs/chart_template_guide/values_files/) file in the helm chart. The mandatory parameters are related to the target vSphere Server SRS registers. The mandatory parameters are commented on in the values file. The user has two options to provide mandatory parameters.<br/>

- Using `--set` parameter of the [helm install](https://helm.sh/docs/helm/helm_install/) command
- Using custom `values.yaml` file

### Mandatory Parameters

| Name              | Description                                                                        |
|-------------------|------------------------------------------------------------------------------------|
| vc.address        | IP or FQDN of the target vCenter Server which SRS registers to                     |
| vc.user           | User with vSphere Administrator rights which is used to register the SRS solution. |
| vc.password       | Password of the vc.user                                                            |
| vc.tls_thumbprint | Optional. SHA1 thumbprint of the vCenter Server TLS certificate. If vCenter Server is using self-signed/default TLS certificates, this parameter is used to verify the vCenter TLS certificate during the registration process.|
|srs.service.hostname|FQDN of the Script Runtime Service. The installation process uses this value to generate a self-signed certificate for TLS termination and to configure the Kubernetes Ingress to do the TLS termination on this hostname. SRS is also registered with this hostname in the target vCenter Lookup Service.|

### Configurable Parameter

| Name              | Description                                                         |Default value |
|-------------------|---------------------------------------------------------------------|--------------|
|srs.pclirunspace_image.repository       |Repository of the Runspace image|projects.registry.vmware.com/script_runtime_service/pclirunspace   |
|srs.pclirunspace_image.tag              |Runspace image tag. The tag matches the official PowerCLI version. PowerCLI 12.1 and above are available as runspace image tags.  |12.1|
|srs.service.limits.max_number_runspaces |Maximum number of running Runspaces. This setting defines the number of parallel running Runspace containers for all users. The maximum number of runspaces is limited because the size of the Kubernetes cluster can be different. The resources a specific Runspace takes depends on the scripts that run in this Runspace.   |5 |
|srs.service.limits.max_runspace_idle_minutes  |SRS automatically shuts down Runspaces that do not run scripts. This setting defines the maximum time in minutes that Runspace can live without running scripts. If this time elapses, SRS schedules the Runspace for deletion.|10|
|srs.service.limits.max_runspace_active_minutes   |SRS automatically shuts down Runspaces that run scripts for more than configured time. The idea is to prevent infinite running scripts to take Runspace resources. This is the time in minutes for the maximum running time of a script in given Runspace.   |60 |
|srs.service.limits.script_history_records_per_user   |The number of last executed script outputs per user. SRS keeps a limited history of produced script outputs per user.   |30 |
|srs.persistence.storage_class_name|SRS can create a Kubernetes persistent volume claim to store the script execution outputs. By default, a persistent volume claim is not created and script execution output is stored in the SRS API Gateway container. If the API Gateway container gets restarted for a reason, the script execution outputs get lost. SRS Administrator can decide to store the script execution outputs on a persistent volume providing valid values for Storage Class and Storage size parameters.   |Unset   |
|srs.persistence.storage_size        |The size of the Kubernetes persistent volume claim which is used to store the script execution outputs.   |Unset   |
|srs.configure_ingress_tls           |Specifies whether to configure the TLS termination rule on the SRS Ingress resource or not. If this value is set to false, TLS is not configured on the ingress resource. The traffic to the service depends on the configured Ingress Controller of the cluster.   |true   |