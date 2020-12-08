Guidelines to troubleshoot PowerCLI running in a Runspace connection issue.<br/>
<br/>
A Runspace can be created with the option to connect PowerCLI to the vCenter ServerSRS is registered to. On runspace creation SRS attaches the VC CA root certificate as a trusted certificate in the runspace container. PowerCLI configuration for validating the certificate is with the default `Unset` value. The base OS of the Runspace is Photon OS, so the `Unset` value is equal to `Fail`. Since the VC CA root certificate is attached to the Runspace container in the trusted certificate store, certificate validation passes. If the process of attaching CA root certificate fails, the PowerCLI connection script will fail with an invalid SSL/TLS certificate.<br/>
<br/>
PowerCLI connection script runs as a script execution in SRS. A user can get the PowerCLI connect script execution from the API and check what are its output and error streams.<br/>
<br/>
If a PowerCLI script fails with `"You are not currently connected to any servers."` error in the error streams, the connect PowerCLI script execution has failed by a reason.<br/>
<br/>

### Procedure

#### 1. SRS User can check the error stream of the latest script execution with name `powerclivclogin`

```bash
GET /api/script-executions/{latest powercliconnect script id}/streams/error
```

#### 2. SRS Administrator can verify the trusted certificates config map is successfully attached on the Runspace pods

```bash
kubectl describe pod <runspace id> -n script-runtime-service
```

Check mounts for a mount from `trusted-certs` config map
```bash
mounts: /etc/ssl/certs/<CA cert file name> from trusted-certs (ro,path="<CA cert file name>")
```

#### 3. SRS Administrator can restart SRS service deleting the `ses-apigateway` pod and all running runspace pods
<br/>

#### 4. If the mount is in place, SRS Administrator can refresh VMCA Root Certificates following [Refresh VMCA Root Certificates](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Refresh-VMCA-Root-Certificates)