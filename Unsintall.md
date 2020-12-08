`helm delete` command uninstalls SRS. `helm delete` command runs a Kubernetes job to remove SRS registration from vSphere. Once the job is completed, the delete command removes all Kubernetes resources created by the install command.<br/>

## Prerequisites

- SRS is installed.

## Procedure
### 1. Find the SRS helm release name. It is needed for the `helm delete` command.
```bash
helm list
```

### 2. Run the `helm delete` command for the SRS installation
```bash
helm delete <helm release name>
```

#### Example
```bash
helm delete srs-1604924766
```

### Result

All SRS Kubernetes resources are removed.