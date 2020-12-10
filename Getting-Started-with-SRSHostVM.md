SRSHostVM is a Photon OS virtual machine with a prepared Kubernetes cluster to run **Script Runtime Service for vSphere (SRS)**. The **Script Runtime Service for vSphere 1.0.0** helm chart and binaries are embedded in the virtual machine.<br/>
<br/>
**1. Download and deploy SRS Host VM ovf**<br/><br/>
Download [SRSHostVM.ovf](https://github.com/vmware/script-runtime-service-for-vsphere/releases/download/v1.0.0/SRSHostVM.ovf), [SRSHostVM.mf](https://github.com/vmware/script-runtime-service-for-vsphere/releases/download/v1.0.0/SRSHostVM.mf), and the vmdk files ([vmdk1.0](https://github.com/vmware/script-runtime-service-for-vsphere/releases/download/v1.0.0/SRSHostVM-disk1.vmdk.000000000), [vmdk1.1](https://github.com/vmware/script-runtime-service-for-vsphere/releases/download/v1.0.0/SRSHostVM-disk1.vmdk.000000001), [vmdk1.2](https://github.com/vmware/script-runtime-service-for-vsphere/releases/download/v1.0.0/SRSHostVM-disk1.vmdk.000000002)). The VM has only one disk which is chunked into three pieces to satisfy the GitHub requirement for uploading files.<br/><br/>

- vSphere Web Client might fail to deploy OVF with chunked vmdk files. Merging the chunks into a single file might be required. [KB Article](https://kb.vmware.com/s/article/2148588).<br/>
- [ovftool](https://docs.vmware.com/en/VMware-Cloud-on-AWS/services/com.vmware.vsphere.vmc-aws-manage-data-center-vms.doc/GUID-6DA60A4B-323A-4F11-BD90-834D601F89BB.html) and [PowerCLI](https://vdc-repo.vmware.com/vmwb-repository/dcr-public/6fb85470-f6ca-4341-858d-12ffd94d975e/4bee17f3-579b-474e-b51c-898e38cc0abb/doc/Import-VApp.html) ovf deploy work seamlessly with chunked vmdks.<br/>
<br/>

**2. VM Login**<br/><br/>
The default password for the root user is _changeme_. However, the user will be prompted to change the password during the first login.<br/>
<br/>

![SRSHostVMInitialLogin.jpg](img/SRSHostVMInitialLogin.jpg)

**3. Install Script Runtime Service for vSphere**<br/>
<br/>
The helm chart is available in the **~/srs** directory.<br/>
<br/>
The installation process registers the **Script Runtime Service for vSphere** to a target vCenter Server. User with vSphere Administrator privileges performs the installation specifying target **vCenter Server address**, **username**, and **password** required for the vCenter registration.<br/>
<br/>
**Install command**<br/>
```bash
helm install ~/srs --generate-name --set vc.address='<vc address>' --set vc.user='<vc administrator user>' --set vc.password='<password>' --set srs.service.hostname='<SRS service FQDN>' [--set vc.tls_thumbprint='<Sha1 VC Tls Certificate thumbprint>'] [--set srs.configure_ingress_tls=false]
```
**Parameters**
| Name              | Description                                                                        |
|-------------------|------------------------------------------------------------------------------------|
| vc.address        | IP or FQDN of the target vCenter Server which SRS registers to                     |
| vc.user           | User with vSphere Administrator rights which is used to register the SRS solution. |
| vc.password       | Password of the vc.user                                                            |
| vc.tls_thumbprint | Optional. SHA1 thumbprint of the vCenter Server TLS certificate. If vCenter Server is using self-signed/default TLS certificates, this parameter is used to verify the vCenter TLS certificate during the registration process.|
|srs.service.hostname|FQDN of the Script Runtime Service. The installation process uses this value to generate a self-signed certificate for TLS termination and to configure the Kubernetes Ingress to do the TLS termination on this hostname. SRS is also registered with this hostname in the target vCenter Lookup Service.|
|srs.configure_ingress_tls  | Specifies whether to configure the TLS termination rule on the SRS Ingress resource or not. If this value is set to false, TLS is not configured on the ingress resource. The traffic to the service depends on the configured Ingress Controller of the cluster. The default value is **true**| 

**Example**<br/>
```bash
helm install ~/srs --generate-name --set vc.address='10.10.10.10' --set vc.user='user@vsphere.local' --set vc.password='password' --set srs.service.hostname='srs.mydomain.com' --set vc.tls_thumbprint='71b11ca6e4861c86f74f33f802aa43f6c9e62f56'
```

![HelmInstall.jpg](img/HelmInstall.jpg)

**4. Access SRS API**<br/>
<br/>
SRS API reference is available on the https://<srs.service.hostname>/swagger<br/>
<br/>

![SRSAPIReference.jpg](img/SRSAPIReference.jpg)

**5. Troubleshooting Installation Issues**<br/>

[Troubleshooting Installation Issues](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Troubleshooting-Installation)

**6. Tips and Tricks**

- SRS Host VM runs KinD Kubernetes cluster with NGINX ingress controller. The NGINX ingress controller routes the incoming HTTPS traffic to the Script Runtime Service API Gateway service.
- The installation creates a self-signed Tls certificate. The Kubernetes ingress controller routes the traffic to the `srs.service.hostname` and uses this certificate for Tls termination. The specific of ingress routing requires to access the SRS using the `srs.service.hostname` but not the VM IP address.

![SRSAPIReference.jpg](img/SrsSelfSignedCertificate.jpg)

- It is possible to use the VM IP address to access the service, but the Tls certificate will be the Tls certificate of the NGINX ingress controller. If you want to use the VM IP address to access the service use `--set srs.configure_ingress_tls=false` on install or update it post-install with the helm upgrade command

```bash
helm upgrade <helm release name> ./srs --set vc.address='<vc address>' --set vc.user='<vc administrator user>' --set vc.password='<password>' --set srs.service.hostname='<SRS service FQDN>' [--set vc.tls_thumbprint='<Sha1 VC Tls Certificate thumbprint>']  --set srs.configure_ingress_tls=false
```

![SrsThroughIP.jpg](img/SrsThroughIP.jpg)

