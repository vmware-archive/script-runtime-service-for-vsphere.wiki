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
   - [Uninstall](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Unsintall)
   - [Replace TLS Certificate](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Replace-TLS-Certificate)
   - [Refresh VMCA Root Certificates](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Refresh-VMCA-Root-Certificates)
- [Features](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Features)
   - [Authentication](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Authentication)
   - [Connect PowerCLI to vCenter Servers](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Connect-PowerCLI-to-vCenter-Servers)
   - [Manage Runspaces](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Manage-Runspaces)
   - [Run Scripts](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Run-Scripts)
      - [Request Script Execution](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Request-Script-Execution)
      - [Read Script Outputs](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Read-Script-Outputs)
      - [Read Script Streams](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Read-Script-Streams)
      - [Script with Parameters](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Script-with-Parameters)
      - [Argument Transformations](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Argument-Transformations)
- [Client-Side SDKs for SRS API](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Client-Side-SDKs-for-SRS-API)
- [Troubleshooting](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Troubleshooting)
   - [Installation](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Troubleshooting-Installation)
   - [PowerCLI Connection Issues](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Troubleshooting-PowerCLI-Connection-Issues)
- [Known Issues](https://github.com/vmware/script-runtime-service-for-vsphere/wiki/Known-Issues)