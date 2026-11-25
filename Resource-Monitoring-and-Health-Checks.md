# Resource Monitoring and Health Checks

🇬🇧 **English** · 🇹🇷 [[Türkçe|Kaynak-Izleme-ve-Saglik-Kontrolleri]]

## Resource monitoring

At a regular interval (default 5 minutes) agents report **CPU usage**, the load average, **memory**, **swap** and the
usage of all local **disks** on their own. No check has to be defined for this. Agent 1.0.2 or later is needed.

- **Server page → Health:** current values and charts of CPU, memory and the fullest disk for the last 24 hours /
  7 days / 30 days. Samples are kept for 30 days.
- **Server list:** the **Resources** column shows CPU, RAM and disk; values close to a limit are orange, values above
  it red.
- **Prometheus:** `netio_patchman_host_cpu_used_percent`, `netio_patchman_host_memory_used_percent`,
  `netio_patchman_host_disk_used_percent` etc.

![Resource usage](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/health.png)

### Automatic warning limits

| Resource | Default limit |
|---|---|
| Disk usage (every file system) | 90 % |
| Memory usage | 95 % |
| CPU usage | 90 % |

A limit exceeded in **two samples in a row** is notified once; recovery is notified too. Limits and the interval are
changed under **Settings → General → Resource monitoring**; 0 turns a limit off. Network file systems (NFS, CIFS) are
not measured.

## Extra health checks

On **Settings → Health checks**, extra checks are defined for all servers, a group or a single server:

| Type | Check |
|---|---|
| HTTP/HTTPS | Does the address answer with the expected status code (optionally the expected text)? |
| TCP port | Is the connection accepted? |
| Service | Is the service running? |
| CPU, memory and disk | Limits for a server or a group |
| Local command (health.d) | Does the script on the server exit with 0? |

Checks run at the monitoring interval and before and after updates. If a check fails beforehand the update does not
run; a check that breaks after the update fails the job.

### Local command checks

The dashboard cannot send a command line to the agent. For a custom check, put the script on the server and enter only
its file name in the dashboard:

```text
/etc/netio-patchman/health.d/<name>                       (Linux: root:root, 0755)
C:\ProgramData\netio-patchman\health.d\<name>.ps1 | .cmd   (Windows)
```

The file and the folder must be owned by root and must not be writable by group or others; otherwise the agent does
not run the script. Exit code 0 means success.
