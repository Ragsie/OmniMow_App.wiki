# Mower software updates

The app tells you when there is a **new version of the mower software** and installs it on the mower
with one tap. This is separate from [app updates](Settings-and-App-Updates#app-updates): the app updates
itself from the app's GitHub releases, the mower updates from the releases of the mower repository.

> Requires OmniMow `v2026.10.23-1` or newer on the mower. Older mowers send
> no `software_update`, and the app shows "Connect to a mower to see its version" or "Unknown".

## How you find out

The mower looks for a new GitHub release by itself, 3 minutes after it starts and then every hour. When
there is one:

* the app shows a notification **"Mower update available"**, once per release (also across app
  restarts). Turn it off in **Settings → Push Notifications → Mower Software Updates**;
* an **update icon** with a green dot appears in the dashboard's app bar (a blue dot while an update is
  being installed). Tap it to open the update dialog;
* **Settings → Updates & About → Mower Software** says "*OmniMow v1.2.0 can be installed*".

Like all [notifications](Notifications), this only works while the app is running and connected to the
mower.

## Installing an update

1. Make sure the mower **is stopped or in the charging station**. The mower refuses the update while it
   mows or drives ("The mower is busy").
2. Open the update dialog (update icon on the dashboard, or **Settings → Mower Software**). It shows the
   installed version, the new one and **What's new** (the release notes).
3. Tap **Install update**.
4. The dialog shows a progress bar while the mower installs. The mower checks out the new release, keeps
   your settings in `/etc/omnimow/robot.env`, rebuilds what changed and restarts its services, then
   reboots by itself (so its motor controllers start fresh). That can take a while (longer when much has
   changed), and the app loses the connection to the mower until it is back.
5. The app reconnects by itself and shows a notification: **"Mower updated"** or **"Mower update failed"**
   with the reason.

**Check now** (shown when no update is waiting) makes the mower look for a new release right away instead
of at its next hourly check.

## States

| Shown in the app | Meaning |
|------------------|---------|
| Up to date (v1.2.0) | The newest release is installed |
| OmniMow v1.3.0 can be installed | A new release is waiting |
| Installing v1.3.0... | The mower is installing it |
| Update failed | Installing failed; the dialog shows why. Details on the mower in `/var/log/omnimow-update.log` |
| Could not check for updates | The mower could not reach GitHub, there is no release yet, or the repository is private without a token on the mower |
| Unknown | The mower has not checked yet, or its software is too old for updates from the app |

## Publishing a mower update

Updates are **GitHub releases made from `main`** in the mower repository: run the **OmniMow Release**
workflow, push a `v*` tag, or make a release by hand on GitHub. The release notes are what the app shows
under *What's new*. See the mower wiki: [Installation → Updating the
software](https://github.com/Ragsie/OmniMow/wiki/Installation#updating-the-software).
