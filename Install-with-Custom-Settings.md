Describes how to override the default settings on the SRS installation.<br/>
There are different ways to override the default SRS settings on install. One way is to use helm --set to specify a custom value for each of the desired settings to configure. Another option is to use own values.yaml file. The third option is to edit the values.yaml included in the SRS helm chart.<br/>
To use `helm --set` you just specify the property name, look at the preceding table with properties for reference, and pass the new value.<br/>

#### Example
```bash
--set srs.service.limits.max_number_runspaces=10
```
The following is the step-by-step guide to edit the SRS helm chart `values.yaml` file before install.<br/>
### Prerequisites
- A Kubernetes cluster.
- Helm package manager to install, upgrade, delete the SRS application
- Ingress Controller to enable external access to the SRS service
- vSphere 6.5 or above
- Administrator privileges to the vSphere which SRS registers to
- The Kubernetes cluster's workloads have network access to the target vSphere.

### Procedure
#### 1. Add the Script Runtime Service helm repository
```bash
helm repo add script_runtime_service https://projects.registry.vmware.com/chartrepo/script_runtime_service
```

#### 2. Pull and extract the SRS helm chart from the repository
```bash
helm pull script_runtime_service/srs --untar
```
srs folder with the SRShelm chart is created in the current directory.<br/>

#### 3. Copy the ./srs/values.yaml to a new <values>.yaml file
```bash
cp ./srs/values.yaml ./myvalues.yaml
```
#### 4. Edit the new <values>.yaml with the updated settings
#### 5. Run the helm install command with the new <values>.yaml file
```bash
helm install -f ./myvalues.yaml ./srs --generate-name
```
#### Example:
```bash
helm install -f ./srs/myvalues.yaml ./srs --generate-name
```
#### 6. Check the service-settings config map contains the provided custom values
```bash
kubectl describe configmap service-settings -n script-runtime-service
```

### What to do next

Initial installation pulls SRS images from a remote repository which can be time-consuming depending on the network connection to the repository server. All the SRS Kubernetes resources are created in the script-runtime-service namespace. Installation triggers a Kubernetes job that performs:<br/>

#### 1. Generates self-signed TLS certificate

#### 2. Registers SRS to vCenter Server

The job runs a Kubernetes pod of srs-setup image. The pod name that runs the job starts with srs-setup
Once the job completes successfully, helm install deletes the Kubernetes job resource and starts the srs-apigateway pod which runs the SRS API Gateway service. If the initial job has failed, Kubernetes resource in the script-runtime-service namespace remains.

### Troubleshoot the initial job failure


#### 1. Check images pull was successful with
```bash
kubectl get job -n script-runtime-service
kubectl describe job <job name> -n script-runtime-service
```
#### 2. If image pull is successful check logs of the initial job, getting the logs of the srs-setup Kubernetes pod.
```bash
kubectl get pod -n script-runtime-service
kubectl logs <srs-setup logs> -n script-runtime-service
```