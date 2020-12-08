SRS Administrator can modify configurations of an SRS installation. Similar to initial configuration the configuration updates requires editing of the `values.yaml` file and running a helm command.<br/>
helm upgrade updates SRS settings. Helm upgrade updates the configmaps, if needed updates vSphere registration, and restarts srs-apigateway pod. helm upgrade command has the same parameters as the helm install command. The vSphere registration update runs in a Kubernetes job. If the job completes successfully, helm deletes the Kubernetes job.<br/>

## Prerequisites

- SRS is installed. Follow Install SRS
- SRS helm chart is downloaded in a local folder with the `helm pull script_runtime_service/srs --untar` command

## Procedure

### 1. Copy `./srs/values.yaml` to a new `<values>.yaml` file
cp ./srs/values.yaml ./myvalues.yaml
### 2. Edit the new `<values>.yaml` with the desired setting
### 3. Find the SRS helm release name. The helm upgrade command works with the installed SRS release name.
```bash
helm list
```
### 4. Run the helm upgrade command with the new values
```bash
helm upgrade <helm release name> -f ./myvalues.yaml ./srs --set vc.address='<vc address>' --set vc.user='<vc administrator user>' --set vc.password='<password>' --set srs.service.hostname='<SRS service FQDN>' [--set vc.tls_thumbprint='<Sha1 VC Tls Certificate thumbprint>']
```
### Example:
```bash
helm upgrade srs-1604924766 -f ./srs/myvalues.yaml ./srs --set vc.address='10.23.80.118' --set vc.user='user' --set vc.password='password' --set srs.service.hostname='srs.mydomain.test' --set vc.tls_thumbprint='71:B1:1C:A6:E4:86:1C:86:F7:4F:33:F8:02:AA:43:F6:C9:E6:2F:56'
```
### 5. Check the service-settings config map contains the new values
```bash
kubectl describe configmap service-settings -n script-runtime-service
```