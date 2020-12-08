Runspace can be requested to create a PowerCLI connection to all linked vCenter Server SRS is registered to. SRS is registered to one vCenter Server but if it is part of Linked Mode configuration SRS can connect PowerCLI for all vCenter Servers that are in Linked Mode. When the PowerCLI connection is requested on the Runspace create request, SRS uses the SSO Token for the authenticated user to call the Connect-VIServer cmdlet. SRS pass the address of the vCenter Server it is registered to on the -Server parameter and passes the -AllLinked switch. PowerCLI creates connections to all linked vCenter Servers on behalf of the user. Connect-VIServer call runs as normal Script Execution in the newly created Runspace.<br/>
<br/>
To request PowerCLI connection specify run_vc_connection_script on the create runspace API<br/>
`POST /api/runspaces`
```json
{
   "run_vc_connection_script": true
}
```
### Example:
```bash
curl -X POST "https://srs.mydomain.test/api/runspaces" -H "accept: application/json" -H "X-SRS-API-KEY: fca89590-e011-4de9-ab8f-890309ff35da " -H "Content-Type: application/json" -d "{\"run_vc_connection_script\":true}"
```