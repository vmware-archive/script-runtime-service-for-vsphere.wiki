SRSHostVM is a Photon OS virtual machine with a prepared Kubernetes cluster to run **Script Runtime Service for vSphere (SRS)**. The **Script Runtime Service for vSphere 1.0.0** helm chart and binaries are embedded in the virtual machine.<br/>
<br/>
**1. Download and deploy SRS Host VM ovf**<br/><br/>
Download SRSHostVM.ovf and vmdk files. The VM has only one vmdk which is chunked into three pieces to satisfy the GitHub requirement for uploading files.<br/><br/>

- vSphere Web Client has issues with deploying OVF with chunked vmdk files, merging the chunks into a single file might be required. [KB Article](https://kb.vmware.com/s/article/2148588).<br/>
- [ovftool](https://docs.vmware.com/en/VMware-Cloud-on-AWS/services/com.vmware.vsphere.vmc-aws-manage-data-center-vms.doc/GUID-6DA60A4B-323A-4F11-BD90-834D601F89BB.html) and [PowerCLI](https://vdc-repo.vmware.com/vmwb-repository/dcr-public/6fb85470-f6ca-4341-858d-12ffd94d975e/4bee17f3-579b-474e-b51c-898e38cc0abb/doc/Import-VApp.html) ovf deploy work seamlessly with chunked vmdks.<br/>
<br/>

**2. VM Login**<br/><br/>
The default password for the root user is _changeme_. However, the user will be prompted to change the password during the first login.<br/>
<br/>

![SRSHostVMInitialLogin.jpg](img/SRSHostVMInitialLogin.jpg)

**Install Script Runtime Service for vSphere**<br/>
<br/>
The helm chart is available in the **~/srs** directory.<br/>
<br/>
Installation process registers the **Script Runtime Service for vSphere** to a target vCenter Server. User with vSphere Administrator privileges performs the installation specifying target **vCenter Server address**, **username**, and **password** required for the vCenter registration.<br/>
<br/>
**Install command**<br/>
```bash
helm install ~/srs --generate-name --set vc.address='<vc address>' --set vc.user='<vc administrator user>' --set vc.password='<password>' --set srs.service.hostname='<SRS service FQDN>' [--set vc.tls_thumbprint='<Sha1 VC Tls Certificate thumbprint>']
```
**Parameters**
| Name              | Description                                                                        |
|-------------------|------------------------------------------------------------------------------------|
| vc.address        | IP or FQDN of the target vCenter Server which SRS registers to                     |
| vc.user           | User with vSphere Administrator rights which is used to register the SRS solution. |
| vc.password       | Password of the vc.user                                                            |
| vc.tls_thumbprint | Optional. SHA1 thumbprint of the vCenter Server TLS certificate. If vCenter Server is using self-signed/default TLS certificates, this parameter is used to verify the vCenter TLS certificate during the registration process.|
|srs.service.hostname|FQDN of the Script Runtime Service. The installation process uses this value to generate a self-signed certificate for TLS termination and to configure the Kubernetes Ingress to do the TLS termination on this hostname. SRS is also registered with this hostname in the target vCenter Lookup Service.|

**Example**<br/>
```bash
helm install~/srs --generate-name --set vc.address='10.23.80.118' --set vc.user='administrator@vsphere.local' --set vc.password='Pa$$word' --set srs.service.hostname='srs.mydomain.com' --set vc.tls_thumbprint='71b11ca6e4861c86f74f33f802aa43f6c9e62f56'
```
