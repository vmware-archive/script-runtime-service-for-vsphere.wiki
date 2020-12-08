Scripts with defined parameters can be requested for a script execution in SRS. SRS supports providing arguments to script parameters on a Script Execution. The arguments for a script parameter are specified in the script_parameters field of the script execution request body. It is an array of structures with three possible fields.<br/>
```json
{ 
   "name": "string", 
   "value": {}, 
   "script": "string"
}
```
The `name` field is the name of the parameter in the script. Positional parameters are not supported by SRS. The `name` field matches the parameter name in the script. SRS call the requested script using the `-<param name> <value>` syntax in PowerShell to provide parameters to a script.<br/>
The `value` field is the name for the parameter. SRS uses PowerShell ConvertFrom-Json to convert the given value on this field to a PowerShell object and then pass it as an argument to the script parameter.<br/>
The `script` field is an option to provide a script that produces an object which will be used as an argument for the script parameter. Script is convenient to produce objects that cannot be transformed from the ConvertTo-Json cmdlet. For example, the user can run a script that accepts a parameter of PowerCLI Virtual Machine type.
```powershell
param( 
   [Parameter]
   [VMware.VimAutomation.Types.VirtualMachine]
   $VM
)

$VM | New-HardDisk
```

To pass an argument to the script above, the user cannot use Value because VMware.VimAutomation.Types.VirtualMachine cannot be produced by ConvertFrom-Json cmdlet. The user can specify the Script field with a value like 
```powershell
Get-VM -Id 'vm-123'
```
As a result SRS produces a Virtual Machine object from the requested script in parameters and will pass it as an argument to the requested script for execution.<br/>
<br/>
The request body for the preceding example is
```json
{ 
   "runspce_id": "pcli-123", 
   "script": "param( [Parameter] [VMware.VimAutomation.Types.VirtualMachine] $VM) $VM | New-HardDisk",
   "script_parameters": [ 
      { 
         "name": "VM", 
         "script": "Get-VM -Id vm-123"
      }
   ]
}
```

Scripts in `script` field of the parameter structure are called Argument Transformation Scripts. SRS has several predefined scripts that can be used as argument transformation helpers for PowerCLI objects. [Argument Transformations](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Argument-Transformations) topic describes how to use the predefined argument transformation scripts.<br/>
<br/>
`script` and `value` fields can be used together. If the script provided on the Script field has a single parameter named "argument", the value from the Value field is passed as an argument to this argument transformation script.<br/>
<br/>
The argument transformation script from the preceding example can be defined as follows
```powershell
param($argument) Get-VM -Id $argument
```
So the user can specify the Id of the VM on the `value` field<br/>
```json
{ 
   "name": "VM", 
   "value": "vm-123", 
   "script": "param($argument) Get-VM -Id $argument"
}
```