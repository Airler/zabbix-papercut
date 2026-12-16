# Zabbix template for PaperCut NG and PaperCut MF monitoring

## Overview

Template for monitoring PaperCut MF and PaperCut NG with Zabbix 8.0 via HTTP agent – without agent configuration customizations or external scripts.

|Property|Value|
|--------|-----|
|Template name|PaperCut by HTTP|
|Template group|Applications|
|Zabbix version|8.0|
|Template version|8.0-1|
|Vendor|Torben Erler (Airler)|

The template uses the PaperCut health API (`/api/health`, `/api/health/devices`, `/api/health/printers`, `/api/health/status`) and the statistics API (`/api/stats/recent-pages-count`). Printers discovered via PaperCut are automatically created as separate Zabbix hosts with an SNMP interface.

## Requirements

- PaperCut MF or PaperCut NG with access to the health API from the Zabbix server or proxy (default port `9191` for HTTP, `9192` for HTTPS)
- PaperCut authorization key (see `http://localhost:9191/app?service=page/OptionsAdvanced` on the PaperCut server)
- Host groups `Discovered hosts` and `Printers` (used by the host prototype)
- Template `ICMP Ping` (linked to the discovered printer hosts)
- Macro `{$SNMP_COMMUNITY}` defined globally or on the PaperCut host (used for the SNMP interface of the discovered printer hosts)

## Setup

> See [Zabbix templates importing](https://www.zabbix.com/documentation/8.0/manual/xml_export_import/templates#importing) for basic instructions on how to import a template.

1. The template `zbx_papercut_by_http.yaml` is imported.
2. A host is created for the PaperCut application server. The interface address is used as `{HOST.CONN}` in all API URLs.
3. The macro `{$PAPERCUT.AUTHKEY}` is set on the host. Other macros can be overridden on the host as required (see [Macros used](#macros-used)).
4. The template `PaperCut by HTTP` is linked to the host.

### HTTPS

HTTPS is enabled per host via host macros:

```text
{$PAPERCUT.SCHEME} = https
{$PAPERCUT.PORT}   = 9192
```

PaperCut uses a self-signed certificate by default. Certificate verification (`verify_peer`/`verify_host`) is disabled in the template. If verification is enabled, the CA certificate must be available on the Zabbix server or proxy (`SSLCALocation`), and the certificate name must match `{HOST.CONN}`.

### Discovered printer hosts

The printer discovery creates a separate host for every printer whose physical printer ID starts with `net://`. The host name and SNMP interface (DNS) are derived from the physical printer ID (`net://<host>` ? `<host>`).

Discovered hosts are added to the groups `Discovered hosts` and `Printers`, are tagged with `report: bartsch buerotechnik` and get the template `ICMP Ping`. Model-specific templates must currently be linked manually.

If several print queues refer to the same physical printer, the discovery reports a duplicate host name for the additional queues. In this case, the error is shown in the *Info* column of the discovery rule.

## Zabbix configuration

No specific Zabbix configuration is required.

### Macros used

|Name|Description|Default|
|----|-----------|-------|
|{$PAPERCUT.AUTHKEY}|<p>Authorization key for the PaperCut instance (secret text). See `http://localhost:9191/app?service=page/OptionsAdvanced` on the PaperCut server.</p>| |
|{$PAPERCUT.SCHEME}|<p>Protocol used for API access: `http` (port 9191) or `https` (port 9192).</p>|`http`|
|{$PAPERCUT.PORT}|<p>Port on which PaperCut is listening.</p>|`9191`|
|{$PAPERCUT.NODATA.TIMEOUT}|<p>Period without data after which PaperCut is considered unavailable.</p>|`30m`|
|{$PAPERCUT.DB.CONN.MAX.WARN}|<p>Threshold for active database connections in % of the maximum.</p>|`90`|
|{$PAPERCUT.DISK.FREE.MIN.CRIT}|<p>Minimum free disk space on the PaperCut server.</p>|`1G`|
|{$PAPERCUT.DISK.UTIL.MAX.WARN}|<p>Threshold for disk space usage in %.</p>|`90`|
|{$PAPERCUT.JVM.MEM.MAX.WARN}|<p>Threshold for JVM memory usage in %.</p>|`90`|
|{$PAPERCUT.MAINT.EXPIRE.WARN}|<p>Remaining maintenance period for the WARNING trigger.</p>|`60d`|
|{$PAPERCUT.MAINT.EXPIRE.AVG}|<p>Remaining maintenance period for the AVERAGE trigger.</p>|`30d`|
|{$PAPERCUT.PRINTERS.ERROR.MAX.WARN}|<p>Threshold for printers in error in %.</p>|`20`|
|{$PAPERCUT.DEVICES.ERROR.MAX.WARN}|<p>Threshold for devices in error in %.</p>|`20`|
|{$PAPERCUT.NOEVAL.BEFORE}|<p>Start of the evaluation window (HHMMSS) for the time-restricted trigger prototypes (disabled by default).</p>|`070000`|
|{$PAPERCUT.NOEVAL.AFTER}|<p>End of the evaluation window (HHMMSS) for the time-restricted trigger prototypes (disabled by default).</p>|`220000`|

## Template links

There are no template links in this template. The host prototype of the printer discovery links the template `ICMP Ping` to the discovered printer hosts.

## Discovery rules

|Name|Description|Type|Key and additional info|
|----|-----------|----|----|
|PaperCut device discovery|<p>Discovery of all devices (MFDs/terminals) from PaperCut.</p>|DEPENDENT|papercut.device.discovery<p>**Master item**: `papercut.api.devices`</p><p>**Preprocessing**:<br>- JSONPath: `$.devices`<br>- Discard unchanged with heartbeat: `6h`</p><p>**LLD macros**: `{#DEVICE_NAME}` ? `$.name`</p><p>**Lifetime**: `30d`</p>|
|PaperCut printer discovery|<p>Discovery of all printers from PaperCut. Additionally creates a host for each physical network printer.</p>|DEPENDENT|papercut.printer.discovery<p>**Master item**: `papercut.api.printers`</p><p>**Preprocessing**:<br>- JSONPath: `$.printers`<br>- Discard unchanged with heartbeat: `6h`</p><p>**LLD macros**: `{#PRINTER_NAME}` ? `$.name`, `{#PHYSICAL_PRINTER_ID}` ? `$.physicalPrinterId`</p><p>**Filter**: `{#PHYSICAL_PRINTER_ID}` matches `^net://`</p><p>**Lifetime**: `30d`</p>|

## Items collected

|Name|Description|Type|Key and additional info|
|----|-----------|----|----|
|PaperCut API: Monitoring|<p>Master item for `/api/health`. No history is stored.</p>|HTTP_AGENT|papercut.api|
|PaperCut API: Devices|<p>Master item for `/api/health/devices`. No history is stored.</p>|HTTP_AGENT|papercut.api.devices|
|PaperCut API: Printers|<p>Master item for `/api/health/printers`. No history is stored.</p>|HTTP_AGENT|papercut.api.printers|
|PaperCut printed pages in the last 60 minutes|<p>Number of pages printed in the last 60 minutes.</p>|HTTP_AGENT|papercut.api.stats.recentPagesCount<p>**Interval**: `10m`</p><p>**Preprocessing**:<br>- JSONPath: `$.recentPagesCount`</p>|
|PaperCut Database Active Connections|<p>Number of active database connections.</p>|DEPENDENT|papercut.database.activeConnections<p>**Preprocessing**:<br>- JSONPath: `$.database.activeConnections`</p>|
|PaperCut Database Active Connections Percentage|<p>Active database connections in % of the maximum. Returns `0` if the maximum is `0`.</p>|DEPENDENT|papercut.database.activeConnections.percentage<p>**Preprocessing**:<br>- JavaScript: `activeConnections / maxConnections * 100`</p>|
|PaperCut Database Max Connections|<p>Maximum number of database connections.</p>|DEPENDENT|papercut.database.maxConnections<p>**Preprocessing**:<br>- JSONPath: `$.database.maxConnections`</p>|
|PaperCut Database Status|<p>Status of the database connection.</p>|DEPENDENT|papercut.database.status<p>**Preprocessing**:<br>- JSONPath: `$.database.status`<br>- Discard unchanged with heartbeat: `6h`</p>|
|PaperCut Devices Count|<p>Total number of devices.</p>|DEPENDENT|papercut.devices.total<p>**Preprocessing**:<br>- JSONPath: `$.devices.count`</p>|
|PaperCut Devices in Error|<p>Number of devices in error.</p>|DEPENDENT|papercut.devices.inErrorCount<p>**Preprocessing**:<br>- JSONPath: `$.devices.inErrorCount`</p>|
|PaperCut Devices in Error Percentage|<p>Devices in error in %.</p>|DEPENDENT|papercut.devices.inErrorPercentage<p>**Preprocessing**:<br>- JSONPath: `$.devices.inErrorPercentage`</p>|
|PaperCut Printers Count|<p>Total number of printers.</p>|DEPENDENT|papercut.printers.total<p>**Preprocessing**:<br>- JSONPath: `$.printers.count`</p>|
|PaperCut Printers in Error|<p>Number of printers in error.</p>|DEPENDENT|papercut.printers.inErrorCount<p>**Preprocessing**:<br>- JSONPath: `$.printers.inErrorCount`</p>|
|PaperCut Printers in Error Percentage|<p>Printers in error in %.</p>|DEPENDENT|papercut.printers.inErrorPercentage<p>**Preprocessing**:<br>- JSONPath: `$.printers.inErrorPercentage`</p>|
|PaperCut Held Jobs Count|<p>Total number of held jobs across all queues.</p>|DEPENDENT|papercut.printers.heldJobCountTotal<p>**Preprocessing**:<br>- JSONPath: `$.printers.heldJobCountTotal`</p>|
|PaperCut Held Jobs Count Max|<p>Highest number of held jobs in a single queue.</p>|DEPENDENT|papercut.printers.heldJobsCountMax<p>**Preprocessing**:<br>- JSONPath: `$.printers.heldJobsCountMax`</p>|
|PaperCut Valid License|<p>Indicates whether the PaperCut license is valid (`true`/`false`).</p>|DEPENDENT|papercut.license.valid<p>**Preprocessing**:<br>- JSONPath: `$.license.valid`<br>- Discard unchanged with heartbeat: `6h`</p>|
|PaperCut Maintenance Remaining Days|<p>Remaining period of the maintenance (upgrade assurance), stored in seconds.</p>|DEPENDENT|papercut.license.upgradeAssuranceRemainingDays<p>**Preprocessing**:<br>- JSONPath: `$.license.upgradeAssuranceRemainingDays`<br>- Custom multiplier: `86400`</p>|
|PaperCut Disk Space Free|<p>Free disk space on the PaperCut server in bytes.</p>|DEPENDENT|papercut.system.diskspace.free<p>**Preprocessing**:<br>- JSONPath: `$.applicationServer.systemMetrics.diskSpaceFreeMB`<br>- Custom multiplier: `1000000`</p>|
|PaperCut DiskSpace Used|<p>Disk space usage on the PaperCut server in %.</p>|DEPENDENT|papercut.system.diskspace.used<p>**Preprocessing**:<br>- JSONPath: `$.applicationServer.systemMetrics.diskSpaceUsedPercentage`</p>|
|PaperCut JVM Memory Used Percentage|<p>JVM memory usage in %.</p>|DEPENDENT|papercut.system.jvmMemoryUsed<p>**Preprocessing**:<br>- JSONPath: `$.applicationServer.systemMetrics.jvmMemoryUsedPercentage`</p>|
|PaperCut Uptime|<p>Uptime of the PaperCut application server, stored in seconds.</p>|DEPENDENT|papercut.system.uptimeHours<p>**Preprocessing**:<br>- JSONPath: `$.applicationServer.systemMetrics.uptimeHours`<br>- Custom multiplier: `3600`</p>|
|PaperCut Version|<p>Version of the PaperCut application server.</p>|DEPENDENT|papercut.system.version<p>**Preprocessing**:<br>- JSONPath: `$.applicationServer.systemInfo.version`<br>- Discard unchanged with heartbeat: `6h`</p>|
|Device {#DEVICE_NAME}: Status|<p>Status of the device.</p>|DEPENDENT|papercut.device.status["{#DEVICE_NAME}"]<p>**Preprocessing**:<br>- JSONPath: `$.devices[?(@.name == "{#DEVICE_NAME}")].state.status.first()`</p>|
|Device {#DEVICE_NAME}: Status Description|<p>Status description of the device.</p>|DEPENDENT|papercut.device.status.description["{#DEVICE_NAME}"]<p>**Preprocessing**:<br>- JSONPath: `$.devices[?(@.name == "{#DEVICE_NAME}")].state.statusDescription.first()`</p>|
|Printer {#PRINTER_NAME}: Held Jobs|<p>Number of held jobs in the queue.</p>|DEPENDENT|papercut.printer.heldjobs["{#PRINTER_NAME}"]<p>**Preprocessing**:<br>- JSONPath: `$.printers[?(@.name == "{#PRINTER_NAME}")].heldJobsCount.first()`</p>|
|Printer {#PRINTER_NAME}: Status|<p>Status of the printer (value map `Printer Status`).</p>|DEPENDENT|papercut.printer.status["{#PRINTER_NAME}"]<p>**Preprocessing**:<br>- JSONPath: `$.printers[?(@.name == "{#PRINTER_NAME}")].status.first()`</p>|

Unless stated otherwise, dependent items use the master item `papercut.api`. Device prototypes use `papercut.api.devices`, printer prototypes use `papercut.api.printers`.

## Web scenarios

|Name|Description|Step URL|
|----|-----------|--------|
|PaperCut Status|<p>Checks the availability of the PaperCut status endpoint (expected HTTP status code `200`, timeout `15s`).</p>|`{$PAPERCUT.SCHEME}://{HOST.CONN}:{$PAPERCUT.PORT}/api/health/status`|

## Triggers

|Name|Description|Expression|Severity|Dependencies and additional info|
|----|-----------|----------|--------|--------------------------------|
|PaperCut API not reachable|<p>The PaperCut status endpoint failed three times in a row. The event name contains the last error message of the web scenario.</p>|`min(/PaperCut by HTTP/web.test.fail[PaperCut Status],#3)>0`|High| |
|PaperCut is not available|<p>No data received for `{$PAPERCUT.NODATA.TIMEOUT}`.</p>|`nodata(/PaperCut by HTTP/papercut.api.stats.recentPagesCount,{$PAPERCUT.NODATA.TIMEOUT})=1`|Average|<p>Manual close: Yes</p><p>**Depends on**:<br>- PaperCut API not reachable</p>|
|PaperCut Database Status not OK|<p>The database status is not `OK`.</p>|`last(/PaperCut by HTTP/papercut.database.status)<>"OK"`|Disaster|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut Active database Connections > {$PAPERCUT.DB.CONN.MAX.WARN}%|<p>Active database connections have been above the threshold for 5 minutes.</p>|`min(/PaperCut by HTTP/papercut.database.activeConnections.percentage,5m)>{$PAPERCUT.DB.CONN.MAX.WARN}`|Warning|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut License not valid|<p>The PaperCut license is not valid. The trigger recovers once the license is valid again.</p>|`last(/PaperCut by HTTP/papercut.license.valid)<>"true"`|Average|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut Maintenance due to expire in {$PAPERCUT.MAINT.EXPIRE.AVG}|<p>The maintenance expires within `{$PAPERCUT.MAINT.EXPIRE.AVG}`.</p>|`last(/PaperCut by HTTP/papercut.license.upgradeAssuranceRemainingDays)<{$PAPERCUT.MAINT.EXPIRE.AVG}`|Average|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut Maintenance due to expire in {$PAPERCUT.MAINT.EXPIRE.WARN}|<p>The maintenance expires within `{$PAPERCUT.MAINT.EXPIRE.WARN}`.</p>|`last(/PaperCut by HTTP/papercut.license.upgradeAssuranceRemainingDays)<{$PAPERCUT.MAINT.EXPIRE.WARN}`|Warning|<p>**Depends on**:<br>- PaperCut is not available<br>- PaperCut Maintenance due to expire in {$PAPERCUT.MAINT.EXPIRE.AVG}</p>|
|Free Space on {HOST.NAME} < {$PAPERCUT.DISK.FREE.MIN.CRIT}|<p>The free disk space was continuously below the threshold for 10 minutes. The trigger recovers once the free disk space has been above the threshold for 10 minutes.</p>|**Problem**: `max(/PaperCut by HTTP/papercut.system.diskspace.free,600s)<{$PAPERCUT.DISK.FREE.MIN.CRIT}`<br>**Recovery**: `min(/PaperCut by HTTP/papercut.system.diskspace.free,600s)>{$PAPERCUT.DISK.FREE.MIN.CRIT}`|High|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut disk space usage high (>{$PAPERCUT.DISK.UTIL.MAX.WARN}%)|<p>The disk space usage has been above the threshold for 15 minutes.</p>|`min(/PaperCut by HTTP/papercut.system.diskspace.used,15m)>{$PAPERCUT.DISK.UTIL.MAX.WARN}`|Warning|<p>**Depends on**:<br>- Free Space on {HOST.NAME} < {$PAPERCUT.DISK.FREE.MIN.CRIT}</p>|
|PaperCut JVM memory usage high (>{$PAPERCUT.JVM.MEM.MAX.WARN}% for 15m)|<p>The JVM memory usage has been above the threshold for 15 minutes.</p>|`min(/PaperCut by HTTP/papercut.system.jvmMemoryUsed,15m)>{$PAPERCUT.JVM.MEM.MAX.WARN}`|Warning|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut: more than {$PAPERCUT.PRINTERS.ERROR.MAX.WARN}% of printers in error|<p>The share of printers in error has been above the threshold for 15 minutes.</p>|`min(/PaperCut by HTTP/papercut.printers.inErrorPercentage,15m)>{$PAPERCUT.PRINTERS.ERROR.MAX.WARN}`|Warning|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut: more than {$PAPERCUT.DEVICES.ERROR.MAX.WARN}% of devices in error|<p>The share of devices in error has been above the threshold for 15 minutes.</p>|`min(/PaperCut by HTTP/papercut.devices.inErrorPercentage,15m)>{$PAPERCUT.DEVICES.ERROR.MAX.WARN}`|Warning|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut has been restarted|<p>The uptime of the PaperCut application server has decreased.</p>|`change(/PaperCut by HTTP/papercut.system.uptimeHours)<0`|Info|<p>Manual close: Yes</p>|
|PaperCut Version has changed|<p>The PaperCut version has changed. The event name contains the new version. Acknowledge to close.</p>|`change(/PaperCut by HTTP/papercut.system.version)=1 and length(last(/PaperCut by HTTP/papercut.system.version))>0`|Info|<p>Manual close: Yes, recovery: none</p><p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut: Device {#DEVICE_NAME} not OK|<p>The device status was not `OK` for the last 5 values.</p>|`count(/PaperCut by HTTP/papercut.device.status["{#DEVICE_NAME}"],#5,"ne","OK")=5`|Info|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut: Device {#DEVICE_NAME} not OK (time-restricted)|<p>Like the trigger above, but only evaluated between `{$PAPERCUT.NOEVAL.BEFORE}` and `{$PAPERCUT.NOEVAL.AFTER}`.</p>|`count(/PaperCut by HTTP/papercut.device.status["{#DEVICE_NAME}"],#5,"ne","OK")=5 and time() > {$PAPERCUT.NOEVAL.BEFORE} and time() < {$PAPERCUT.NOEVAL.AFTER}`|Info|<p>Disabled by default</p><p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut: Printer {#PRINTER_NAME} not OK|<p>The printer status was not `OK` for the last 5 values.</p>|`count(/PaperCut by HTTP/papercut.printer.status["{#PRINTER_NAME}"],#5,"ne","OK")=5`|Warning|<p>**Depends on**:<br>- PaperCut is not available</p>|
|PaperCut: Printer {#PRINTER_NAME} not OK (time-restricted)|<p>Like the trigger above, but only evaluated between `{$PAPERCUT.NOEVAL.BEFORE}` and `{$PAPERCUT.NOEVAL.AFTER}`.</p>|`count(/PaperCut by HTTP/papercut.printer.status["{#PRINTER_NAME}"],#5,"ne","OK")=5 and time() > {$PAPERCUT.NOEVAL.BEFORE} and time() < {$PAPERCUT.NOEVAL.AFTER}`|Warning|<p>Disabled by default</p><p>**Depends on**:<br>- PaperCut is not available</p>|

The time-restricted trigger prototypes have the same name in Zabbix as their unrestricted counterparts. The suffix "(time-restricted)" is only used in this table for distinction. Outside the evaluation window, these triggers switch to OK and fire again at the start of the next window if the problem persists.

## Graphs

|Name|Items|
|----|-----|
|PaperCut Held Jobs|PaperCut Held Jobs Count, PaperCut Held Jobs Count Max|

## Value maps

|Name|Mappings|
|----|--------|
|Printer Status|`OK` ? OK, `PAPER_JAM` ? Paper Jam, `NOT_OK` ? NOT OK|

## Feedback

Please report any issues with the template here in the "Issues" tab.
