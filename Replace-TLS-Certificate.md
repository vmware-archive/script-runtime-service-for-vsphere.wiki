SRS generates a self-signed certificate for the TLS termination on install. The TLS certificate is stored in a Kubernetes secret. SRS is registered in the vCenter Inventory Service with this TLS certificate. To update the TLS Certificate, you must update the Kubernetes secret with the new certificate and to run the `help upgrade` command. The `helm upgrade` command updates the vCenter Server registration with the new certificate and restarts the SRS API Gateway pod.

## Prerequisites
- SRS is installed

## Procedure

### 1. Replace the Kubernetes TLS secret resource with a new TLS certificate
SRS TLS certificate is stored in a Kubernetes TLS secret named `srs-tls` in the `script-runtime-service` namespace. To update the TLS secret, first delete the existing TLS secret and then create the new one with the new certificate using `kubectl`. To perform these actions, use the following commands
```bash
kubectl delete secret srs-tls -n script-runtime-servicekubectl create secret tls srs-tls -n script-runtime-service --key=./tls.key --cert=./tls.crt
```
### 2. Find the SRS helm release name. It is needed for the `helm upgrade` command.
```bash
helm list
```
### 3. Update the TLS certificate on vCenter Server which SRS is registered to.
To update the vCenter registration with the new TLS certificate, use the helm upgrade command which updates the SRS endpoint in the vCenter Inventory Service with the new TLS certificate.
```bash
helm upgrade <srs helm release name> <srs helm chart> --set vc.address='<>' --set vc.address='<vc address>' --set vc.user='<vc administrator user>' --set vc.password='<password>' --set srs.service.hostname='<SRS service FQDN>' [--set vc.tls_thumbprint='<Sha1 VC Tls Certificate thumbprint>']
```

### Example:
```bash
helm upgrade srs-1604924766 -f ./srs/myvalues.yaml ./srs --set vc.address='10.23.80.118' --set vc.user='user' --set vc.password='password' --set srs.service.hostname='srs.mydomain.test' --set vc.tls_thumbprint='71:B1:1C:A6:E4:86:1C:86:F7:4F:33:F8:02:AA:43:F6:C9:E6:2F:56'
```