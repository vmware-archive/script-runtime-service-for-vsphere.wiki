Guidelines to troubleshoot and repair installation issues.<br/>
<br/>
`helm` performs the SRS installation. `helm` generates Kubernetes yaml files from templates and values and calls `kubectl apply`. Kubernetes deployment might fail for different reasons.<br/>
<br/>
- Kubernetes creates pods with containers from SRS images. If the images do not exist on the target Kubernetes node, they are pulled from a remote repository. One point of failure is downloading images from the remote repository.
- SRS installation runs vCenter Server registration steps as part of the installation. vCenter Server registration actions run in a Kubernetes pod of the srs-setup image container. This container communicates with the target vCenter Server. This specific task might fail by different reasons, like connectivity issues with the target vCenter Server, or incorrect parameters provided by the user.
- `helm delete` command removes all SRS Kubernetes objects and also removes SRS registration from the vCenter Server. If SRS objects are deleted manually from Kubernetes, vCenter Server registration will remain which might be a problem if new SRS installation is triggered afterward.<br/>

`helm install --dry-run` produces the Kubernetes yaml result which can be reviewed before running the real deployment.<br/>
<br/>
Successful installation produces Kubernetes namespace script-runtime-service. One pod running the `srs-apigateway` container is expected to present in the script-runtime-service namespace.<br/>
<br/>

Troubleshooting of installation failures is performed by exploring created Kubernetes objects status and logs with the `kubectl` command.

### Procedure

#### 1. Get pods in script-runtime-service namespace and check their status
```bash
kubectl get pod -n script-runtime-service
```
#### 2. If there are pods in ImagePullBackOff state, there is a problem with pulling images from repository. Check pod details for image pull errors.
```bash
kubectl describe pod <pod in bad state>
```
#### 3. `srs-register` pod exists in the `script-runtime-service` namespace
The installation runs the initial configuration and VC registration steps in a pod with name srs-register. If the installation is successful, helm deletes the srs-register pod. If this pod exists in the script-runtime-service namespace, there are issues with the initial configuration steps.<br/>
Check the pod logs for errors. Errors in the log provide enough information for the root cause of the failures.<br/>
```bash
kubectl logs <register pod name> -n script-runtime-service
```

#### 4. In case there are errors caused by incorrect user input, delete the current helm installation, fix the errors, then run `helm install` again.

Always use `helm delete` to remove a SRS installation to prevent remaining SRS registration on the VC.<br/>
<br/>
Use `helm list` to get the srs installation name.<br/>
<br/>
The delete command is:
```bash
helm delete <srs installation name>
```

#### 5. In case `helm delete` fails in the `srs-unregister` pod
##### a. check the logs of this pod
```bash
kubectl logs <register pod name> -n script-runtime-service
```
##### b. delete the `script-runtime-service` namespace which will delete all the SRS resources.
```bash
kubectl delete namespace script-runtime-service
```
