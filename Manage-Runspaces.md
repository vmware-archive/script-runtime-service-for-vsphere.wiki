Runsapace is a PowerShell instance running in a dedicated container as a Kubernetes pod on the Kubernetes cluster. Runspace hosts the script running engine. Runspaces run in containers to isolate different users scripts and to isolate the script runtime from the hosting infrastructure. Multiple users can access SRS and run scripts. Different users are isolated in their own PowerShell runtime without access to other users script runtime and the underlying infrastructure. A user can create more than one runspace. So single user can run scripts simultaneously in isolated runspace. User can use one runspace to run multiple scripts sequentially.<br/>
<br/>
SRS presents Runspace as an API Resource with unique Id, name optionally given by the user, and state. The state of a Runspace switches during the Runspace life cycle. When Runspace creation is requested, a Runspace resource is returned in creating state. Once a runspace is prepared for running its state is switch to ready. A Runspace is in active state when it is busy running a script. Active runpsaces do not accept script execution requests.<br/>
<br/>
Create Runspace API has no mandatory parameters. A user has the option though, to specify a name for a Runspace. Available Runspace APIs are
### Create Runspace
`POST /api/runspaces`
Optionally the user can specify name and run_vc_connection_script in the body of this operation.
```json
{ 
   "name": "string",
   "run_vc_connection_script": true
}
```
### Retrieval of single or all Runspaces
```
GET /api/runspaces
```
```
GET /api/runspaces/{id}
```
### Delete Runspace
```
DELETE /api/runspaces/{id}
```
Delete command deletes the Runspace pod in the Kubernetes cluster. If there is a script running when delete is requested, it is forcefully stopped by the pod removal operation. If there is no running script and PowerCLI connection is established on the Runspace creation, delete operation requests a Disconnect-VIServer script to close the active connections before destroying the Runspace Kubernetes pod.