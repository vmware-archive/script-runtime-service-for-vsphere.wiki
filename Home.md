# Script Runtime Service for vSphere User Guide

The **Script Runtime Service for vSphere** (SRS) is a Kubernetes web service application with REST API endpoint that registers to a vCenter Server. It enables vSphere users to run PowerCLI cmdlets and scripts through an HTTP API.

**Features**
- Create/Delete PowerCLI instances
- Initialize PowerCLI connection to all linked vCenter Servers on behalf of the user
- Run PowerShell/PowerCLI commands and scripts
- Pass arguments of any type to script parameters 
- Serialize script execution output object in Text or JSON format

**Required deployment infrastructure**
- A Kubernetes cluster with network access to the management interface of the target vCenter Servers

**Contents**

- [Install SRS on a Kubernetes Cluster](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Install-SRS)
- [Install SRS on a VM](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Getting-Started-with-SRSHostVM)
- [Try SRS API](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Getting-Started-with-SRS-API)
- [Architecture](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Architecture)
- [Install and Configure SRS with Helm](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Install-and-Configure-SRS-with-Helm)
   - [Initial Configuration](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Initial-Configuration)
   - [Install with Custom Settings](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Install-with-Custom-Settings)
   - [Update Settings](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Update-Settings)
   - [Uninstall](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Uninstall)
   - [Replace TLS Certificate](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Replace-TLS-Certificate)
   - [Refresh VMCA Root Certificates](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Refresh-VMCA-Root-Certificates)