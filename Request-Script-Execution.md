To request a script execution one have to have a Runsapce in `ready` state. Script execution request has two mandatory parameters. The runspace Id of the Runspace resource that will run the script and the Script text. The script is provided as text by the user. It can be a multi-line text. The goal of SRS is to run users' scripts without modification. User requests a script execution with the content of a script. SRS returns a Script Execution resource with unique Id. User can track the Script Execution progress with the returned Id.<br/>
<br/>
Create Script Execution API is<br/>
```
POST /api/script-executions
```
Mandatory parameters are in the body of the create script execution request
```json
{ 
   "runspace_id": "string",
   "script": "string"
}
```

Optionally the user can set name of the script execution resource. The default output object format is Text.<br/>
Optionally the user can request the output object format to be JSON.<br/>
Since SRS philosophy is to run a script of the users without making them to do modification of their existing scripts, Script Execution request supports providing arguments to scripts with parameters. There are separate topics for running scripts with parameters [Script with Parameters](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Script-with-Parameters), [Argument Transformations](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Argument-Transformations)<br/>
<br/>
To track a script execution there are APIs to get a single script execution, and to list all script executions.
```
GET /api/script-executions/{id}
```
```
GET /api/script-executions
```
Users can request cancellation of a running script. The cancellation of a script in SRS is equivalent of pressing Ctrl+C in the console.<br/>

Request Script Execution cancellation API is
```
POST /api/script-executions/{id}/cancel
```