# Update Management

🇬🇧 **English** · 🇹🇷 [[Türkçe|Guncelleme-Yonetimi]]

## Update jobs

Every action started from the dashboard is a job: **security updates**, **all updates**, **selected packages**,
**restart services**, **reboot the server**, **refresh inventory**. Jobs run on the agent's next connection (by default
within a minute); the job page shows the command output and the exit code.

![Update job](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/job.png)

**Verification:** The agent reads the pending updates again before and after the update. If all targets were updated
the job is *succeeded*, if some are left it is *partially succeeded*, if none was updated it is *failed*. **Retry
remaining** opens a new job for the remaining packages only.

## Preview (dry-run) and approval

An update started from a server page first runs in the package manager's simulation mode (APT, DNF, YUM, Zypper). The
packages to be updated, installed, removed and downgraded, the download size and whether a reboot will be needed are
shown; the update starts **after approval**.

## Packages not to update

Patterns such as `kernel*`, `mysql-*` or `KB5034439` for all servers, a group or a single server. These packages are
skipped in every job from the dashboard, schedules and the API.

## Scheduled updates

Rules such as "every Sunday at 03:00, security updates on the Web group, maintenance window 2 hours". If the agent does
not connect within the window, the job does not run and is marked *expired*. Optionally the server reboots within the
window if the update requires it.

With **Require an approval for each maintenance window** a window does not start on its own: an operator approves it
with **Approve window**, in advance or while it is open. When the window opens unapproved, a notification is sent;
a window that ends without approval is skipped and audited. Changing the schedule withdraws an approval.

![Scheduled update](https://raw.githubusercontent.com/alptekinsunnetci/netio.patchman/main/docs/images/schedule.png)

## Rolling updates

Updating many servers in stages:

- **Canary:** a few servers first; optionally the rollout waits for approval after the canary.
- **Stages:** stages of equal size, or by group order (one group per stage).
- **Safety limits:** maximum parallel jobs, a wait between stages, a maximum failure rate. If the rate is exceeded, the
  rollout stops on its own.
- Pausing, resuming and cancelling are done by hand and written to the audit log.

## Safe updates with health checks

Defined extra checks (HTTP, TCP, service, local script) run before and after the update. If a check fails beforehand
the update does not run; a check that breaks afterwards fails the job. See
[[Resource Monitoring and Health Checks|Resource-Monitoring-and-Health-Checks]].

## Rollback

No snapshots needed. The package versions before and after every job are stored. **Check whether the selected can be
rolled back** looks, without changing anything, whether the old versions are still in the repositories; **Approve and
roll back** returns to the old versions with the package manager and verifies the result package by package. Packages
that did not go back are never shown as a success. Alpine (apk) and Windows Update are not supported.

## Windows

The updates pending in Windows Update are listed (KB number, title, Microsoft severity); security updates, all updates
or selected KBs are installed. On servers with winget, third-party programs are updated as well.
