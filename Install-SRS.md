# Install SRS

## Prerequisites
- A Kubernetes cluster
- vCenter Server 6.5 or above
- Administrator privileges to the vCenter Server which SRS registers to
- The Kubernetes cluster's workloads have network access to the vCenter Server
- Helm package manager to install, upgrade, delete SRS deployment
- Ingress Controller

## Procedure
### 1. Add the Script Runtime Service helm repository<br/>
```bash
helm repo add script_runtime_service https://projects.registry.vmware.com/chartrepo/script_runtime_service
"script_runtime_service" has been added to your repositories
```

### 2. Install SRS with target vCenter Server parameters

Specify the vCenter Server address, administrator user name, password, and in case vCenter Server uses a self-signed TLS certificate specify the TLS certificate SHA1 thumbprint.
```bash
helm install script_runtime_service/srs --generate-name --set vc.address='<vc address>' --set vc.user='<vc administrator user>' --set vc.password='<password>' --set srs.service.hostname='<SRS service FQDN>' [--set vc.tls_thumbprint='<Sha1 VC Tls Certificate thumbprint>']
```

The `helm install` command deploys the SRS Kubernetes application, and performs the registration to the target vCenter Server. The install command launches a Kubernetes job that performs the following actions:<br/>
<br/>
- Generates a self-signed TLS certificate for the SRS endpoint. This self-signed certificate can be replaced later.
- Registers SRS to the target vCenter Server. For this operation, a user with vSphere administrator privileges is required. The password given to the `vc.password` parameter is not preserved anywhere, it is used only once for the Register to the vCenter Server operation.
- `srs.service.hostname` is the FQDN of the SRS service. The IP address of the ingress controller that serves SRS must have a DNS record with that name. The install command deploys a Kubernetes ingress resource that has a rule for the TLS termination with this host name.

#### Example
```bash
helm install script_runtime_service/srs --generate-name --set vc.address='10.23.80.118' --set vc.user='administrator@vsphere.local' --set vc.password='password' --set srs.service.hostname='srs.mydomain.com' --set vc.tls_thumbprint='71b11ca6e4861c86f74f33f802aa43f6c9e62f56'
```

The `helm install` command returns the result with the generated name for the SRS deployment.
##### Example output:
```bash
NAME: srs-1604476856
LAST DEPLOYED: Wed Nov 4 08:00:57 2020
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
```

### 3. Verify the SRS API gateway pod is running in the `script-runtime-service` namespace

```bash
kubectl get pod -n script-runtime-service
```

### 4. Verify the SRS API is available
Ingress controller routes the traffic through the SRS ingress so that SRS API must be available on the ingress controller EXTERNAL IP. DNS for this external IP must be configured with the given SRS hostname.<br/>
<br/>
Verify that the SRS API is accessible on
```
https://<srs hostname>/swagger
```