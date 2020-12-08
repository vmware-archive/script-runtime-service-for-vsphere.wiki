PowerShell runtime streams are recorded as records of message and time of arrival by SRS. There are five streams that are collected for a script execution Information, Error, Warning, Debug, and Verbose. Streams give information of what else than script out specific script has been produced during the script execution. Error stream contains all non-terminating errors. SRS considers script execution as successful when there are non-terminating errors.<br/>
<br/>
Script Execution Streams API is<br/>
```
GET/api/script-executions/{id}/streams/{stream-type}
```
Available stream types are `Error`, `Warning`, `Information`, `Debug`, and `Verbose`.