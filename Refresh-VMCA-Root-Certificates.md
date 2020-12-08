On install SRS helm chart runs a job which performs the vCenter Server registration. One of the actions that is performed with this job is to download the vCenter Servers CA root certificates and persist them in a Kubernetes config map. The CA root certificates are mounted on the Runspace containers in the trusted certificates store location. If a CA root certificate of a vCenter Server is updated, SRS deployment has to updated to download the newer certificate. As a result PowerCLI can connect to the target vCenter Servers with the default setting for handling invalid certificates.<br/>
`helm upgrade` command always runs actions to download the CA certificates from the vCetner Servers, and refresh the Kubernetes config map that stores them.

## Prerequisites
- SRS is installed

## Procedure

### 1. Find the SRS helm release name. It is needed for the `helm upgrade` command.
```bash
helm list
```

### 2. To update CA certificates, run `helm upgrade` command
```bash
helm upgrade <srs helm release name> <srs helm chart> --set vc.address='<>' --set vc.address='<vc address>' --set vc.user='<vc administrator user>' --set vc.password='<password>' --set srs.service.hostname='<SRS service FQDN>' [--set vc.tls_thumbprint='<Sha1 VC Tls Certificate thumbprint>']
```

### Example:
```bash
helm upgrade srs-1604924766 -f ./srs/myvalues.yaml ./srs --set vc.address='10.23.80.118' --set vc.user='user' --set vc.password='password' --set srs.service.hostname='srs.mydomain.test' --set vc.tls_thumbprint='71:B1:1C:A6:E4:86:1C:86:F7:4F:33:F8:02:AA:43:F6:C9:E6:2F:56'
```