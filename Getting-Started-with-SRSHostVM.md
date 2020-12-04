SRSHostVM is a Photon OS virtual machine with a prepared Kubernetes cluster to run **Script Runtime Service for vSphere (SRS)**. The **Script Runtime Service for vSphere 1.0.0** helm chart and binaries are embedded in the virtual machine.<br/>
<br/>
**VM Login**<br/>
The default password for the root user is _changeme_. However, the user will be prompted to change the password during the first login.<br/>
<br/>
**Install Script Runtime Service for vSphere**<br/>
<br/>
The helm chart is available in the **~/srs** directory.<br/>
<br/>
Installation process registers the **Script Runtime Service for vSphere** to a target vCenter Server. User with vSphere Administrator privileges performs the installation specifying target **vCenter Server address**, **username**, and **password** required for the vCenter registration.<br/>
<br/>
**Install command**<br/>
```bash
helm install script_runtime_service/srs --generate-name --set vc.address='<vc address>' --set vc.user='<vc administrator user>' --set vc.password='<password>' --set srs.service.hostname='<SRS service FQDN>' [--set vc.tls_thumbprint='<Sha1 VC Tls Certificate thumbprint>']
```
**Parameters**
| Name              | Description                                                                        |
|-------------------|------------------------------------------------------------------------------------|
| vc.address        | IP or FQDN of the target vCenter Server which SRS registers to                     |
| vc.user           | User with vSphere Administrator rights which is used to register the SRS solution. |
| vc.password       | Password of the vc.user                                                            |
| vc.tls_thumbprint | Optional. SHA1 thumbprint of the vCenter Server TLS certificate. If vCenter Server is using self-signed/default TLS certificates, this parameter is used to verify the vCenter TLS certificate during the registration process.|
|srs.service.hostname|FQDN of the Script Runtime Service. The installation process uses this value to generate self-signed certificate for TLS termination and to configure the Kubernetes Ingress to do the TLS termination on this hostname. SRS is also registered with this hostname in the target vCenter Lookup Service.|

**Example**<br/>
```bash
helm install script_runtime_service/srs --generate-name --set vc.address='10.23.80.118' --set vc.user='administrator@vsphere.local' --set vc.password='Pa$$word' --set srs.service.hostname='srs.mydomain.com' --set vc.tls_thumbprint='71b11ca6e4861c86f74f33f802aa43f6c9e62f56'
```
