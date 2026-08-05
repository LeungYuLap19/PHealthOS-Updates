# PHealth OS Updates

Public release host for PHealth OS. This repository holds signed installers and the
update manifests our clients read. There is no source code here.

## Download

### **[→ Get the latest release](https://github.com/LeungYuLap19/PHealthOS-Updates/releases/latest)**

Always install from the **latest** release. Older tags stay published so appliances can
roll back to them, but they are not supported for new installs.

| Product | Platform | File |
|---|---|---|
| PHealth OS | Windows x64 | `PHealth.OS_<version>_x64-setup.exe` |
| PHealth OS Edge | Windows x64 | `PHealth.OS.Edge_<version>_x64-setup.exe` |
| PHealth OS Edge backend | Linux arm64 | `phealthos-edge-backend_<version>_linux_arm64.tar.gz` |

**macOS — deferred.** Not currently released. Windows and the Linux appliance only.

**Windows:** download and run the `.exe`. Both products update themselves from this
repository afterwards, so this is the only manual download you need.

**PHealth OS vs PHealth OS Edge:** PHealth OS runs the monitoring backend on the same
machine. PHealth OS Edge is a thin client that connects to a separate Linux appliance
running the Edge backend — install the appliance first.
