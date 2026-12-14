# 🧩 n8n version check & email notification

Get an email when the selected [n8n Docker release](https://hub.docker.com/r/n8nio/n8n/tags) is newer than your self-hosted n8n 3 instance. Choose `latest` (stable, default) or `beta` (preview) in **Release channel**. Each message includes the channel, the installed version, the available version and a link to the matching GitHub release.

The workflow **checks hourly** and sends a reminder only when the last email for that version is **more than eight hours old**. You decide when to install the update.

---

## 📦 Available Versions

**New in v3.1.0:** Choose `latest` or `beta` in the [Release channel node](#choose-a-release-channel). The default is `latest`, so existing stable installations can keep their current channel.

| n8n version | Workflow release | Status | Download |
| --- | --- | --- | --- |
| n8n 3.x | [v3.1.0](https://github.com/MKupi/n8n-version-check/releases/tag/v3.1.0) | 🟢 Stable release | [Workflow JSON for n8n 3](https://github.com/MKupi/n8n-version-check/releases/download/v3.1.0/n8n-version-check_notification.json) |
| n8n 2.x | [v2.0.0](https://github.com/MKupi/n8n-version-check/releases/tag/v2.0.0) | 🟡 Legacy | [Workflow JSON for n8n 2](https://github.com/MKupi/n8n-version-check/releases/download/v2.0.0/n8n-version-check_notification.json) |

---

## ✨ Features

- 🔍 Identifies the release behind the selected Docker tag by matching Docker image digests.
- 🧩 Verifies that the numeric version tag and the selected channel point to the same Linux/ARM64 image.
- 🔢 Compares version numbers numerically, so `3.10.0` correctly ranks above `3.9.9`.
- 💾 Tracks the last successful email submission separately for each release in an n8n Data Table.
- 📧 Sends a direct link to the release notes using your SMTP account. No AI service is required.
- ⚙️ Lets you configure the check frequency and reminder interval independently.

---

## 🏗️ Workflow Overview

| Step | Node | What happens |
| --- | --- | --- |
| 1 | **Schedule Trigger** | Starts a check every hour by default. |
| 2 | **Shell Command** | Runs `n8n --version` to read the installed version. |
| 3 | **Release channel** | Sets `releaseChannel` to `latest` or `beta` for the whole run. |
| 4 | **HTTP Request** | Retrieves the SHA-256 digest for the selected Docker Hub tag. |
| 5 | **Docker tags** | Searches the [tag list](https://hub.docker.com/v2/namespaces/n8nio/repositories/n8n/tags?page_size=100) for a numeric version with the same digest, 100 tags at a time. |
| 6 | **Compare versions** | Checks the ARM64 image and compares the major, minor and patch numbers. Only tags in `major.minor.patch` format qualify, even on the beta channel. |
| 7 | **If (updateNeeded)** | Continues only when the Docker version is newer. |
| 8 | **Upsert row(s)** | Finds the row for this release or creates one, preserving any previous send time. |
| 9 | **If (send window)** | Allows the first email for a release or a reminder after the configured interval. |
| 10 | **Send email** | Submits an HTML message to your SMTP server. |
| 11 | **Update row(s)** | Records the send time after the SMTP server accepts the message. |

If the installed version is current or the reminder interval has not elapsed, the run ends at **No Operation, do nothing**.

---

## 🧮 Required Data Table

**This workflow requires an n8n Data Table.** It uses the table to remember which releases you have already been notified about across separate workflow runs.

Create a table in your n8n project, for example `n8n update info`. Add these two columns using the exact names shown below.

| Column | Type | What to store |
| --- | --- | --- |
| `n8nVersion` | String | Release number, for example `3.5.8`. The workflow uses this value to find the row. |
| `emailSent` | Date (date and time) | Time of the last successful SMTP submission. Leave this empty until the first email is sent. |

You can start with an empty table. After importing the workflow, select **the same table in both nodes** and verify their mappings.

- **Upsert row(s)** matches `n8nVersion` against `latestVersion` from the comparison and writes only the version number.
- **Update row(s)** matches the version returned by **Upsert row(s)** and sets `emailSent` to `{{ $now }}`.

**Both channels share the same history for a given version.** Switching channels does not reset the reminder timer. Use separate tables if you run two copies and want independent notifications.

For example, if you received a notification for `3.5.8` an hour ago, the next check skips that reminder. If `3.5.9` becomes available in the meantime, its new row has no send time, so you get an email on the first check that detects it.

---

## ⚙️ Configuration

### Choose a release channel

Open **Release channel** and set the `releaseChannel` field to one of these lowercase values. Save and publish the workflow to apply the change to scheduled checks.

| Value | Docker image | When to use it |
| --- | --- | --- |
| `latest` (default) | [`n8nio/n8n:latest`](https://hub.docker.com/v2/namespaces/n8nio/repositories/n8n/tags/latest) | Track stable releases. |
| `beta` | [`n8nio/n8n:beta`](https://hub.docker.com/v2/namespaces/n8nio/repositories/n8n/tags/beta) | Track preview releases. |

This setting changes only the comparison. It never switches or updates the running container. The output field `latestVersion` holds the numeric version of whichever channel you selected.

### Schedule and email

| Setting | Where to change it | Default or action |
| --- | --- | --- |
| Check frequency | **Schedule Trigger** | Every hour |
| Reminder interval | **If (send window)** | Change the `8` in `$now.minus({hours: 8})` to the desired number of hours. Keep the empty timestamp condition for first notifications. |
| Notification history | **Upsert row(s)** and **Update row(s)** | Select your project's data table in both nodes. |
| Mail server | **Send email** | Select your SMTP credentials. |
| Email addresses | **Send email** | Replace the **From Email** and **To Email** placeholders. |

The workflow checks the reminder interval only when it runs. If an email went out at 09:00, a check at exactly 17:00 is still too early. A check at 17:01 qualifies if the update is still available.

---

## 🛡️ Error Handling

Both HTTP nodes use a **20-second timeout** and allow up to **three attempts** with a **five-second pause** between attempts. The tag search stops at the first page with a matching numeric tag, the end of the list or the 100-page limit.

| Symptom | What to check |
| --- | --- |
| **Shell Command** fails | Verify that Execute Command is available and that `n8n --version` works where the workflow runs. |
| A Docker Hub request fails | Verify that `releaseChannel` is exactly `latest` or `beta`. Check the HTTP status and outbound access to `hub.docker.com` in the failed execution. |
| **Compare versions** stops with an error | Inspect the installed version and the fetched tags. The workflow requires one distinct matching version across the pages it read and a matching Linux/ARM64 digest. If the selected tag changed during the check, retry later. |
| **Send email** fails | Check SMTP credentials and addresses. The workflow records a new timestamp only after a successful submission. |

Avoid starting a manual run while a scheduled check is in progress. Both runs could read the same timestamp before either updates it and send duplicate emails.

---

## 🧪 Testing

### Check the live versions without sending email

1. Select **Compare versions** and choose **Execute step** to run the comparison and its inputs.
2. Inspect the output. For example, an available update might look like this:

   ```json
   {
     "installedVersion": "3.5.6",
     "latestVersion": "3.5.8",
     "updateNeeded": true,
     "releaseChannel": "latest"
   }
   ```

3. To check the other channel, change `releaseChannel` and repeat the step. Verify the channel in the output, then restore your preferred value. Both tags can point to the same version. Stop at **Compare versions** to avoid table writes and email.

### Simulate an update

Pin a single output item on **Shell Command** with `stdout` set to `1.0.0`. Execute **Compare versions** again. For a newer Docker release, expect `updateNeeded` to be `true`. Set `stdout` to the exact version returned as `latestVersion` and repeat the check to verify the `false` result.

**Remove the pinned data before publishing.** A full workflow run can write to the table and send a real email.

---

## 📬 Example Email Output

**Subject:** New n8n version available (latest): 3.5.8

> **New n8n version available!**\
> Docker channel: **latest**\
> Installed: 3.5.6\
> Latest: 3.5.8\
> See [release notes](https://github.com/n8n-io/n8n/releases/tag/n8n%403.5.8)

---

## 🧰 Compatibility

- Designed for **self-hosted n8n 3** with the **Execute Command** node available. The command must report the version of the instance you want to monitor.
- Expects a numeric installed version such as `3.5.6`.
- Requires a matching **Linux/ARM64** image even if the workflow runs on a different architecture. This check is useful for Raspberry Pi installations.
- Requires HTTPS access to Docker Hub, an n8n Data Table and an SMTP account.

---

## 📄 Installation

**Upgrading from v3.0.0?** You can reuse your existing data table and SMTP credentials. Reconnect them after import and check the schedule and email addresses. If you import a separate copy, disable the old workflow before publishing the replacement to avoid duplicate notifications.

1. Download [n8n-version-check_notification.json](https://github.com/MKupi/n8n-version-check/releases/download/v3.1.0/n8n-version-check_notification.json) from the v3.1.0 release.
2. In the n8n editor, choose **Import from File** and select the downloaded JSON. Leave the workflow unpublished during setup.
3. Create the [required data table](#-required-data-table) and select it in both table nodes.
4. [Choose a release channel](#choose-a-release-channel) and configure SMTP, email addresses and timing as described in **Configuration**.
5. [Test the comparison](#-testing) and remove any pinned data.
6. Publish the workflow to enable scheduled checks.

---

## 👨‍💻 Author

**Marco Kuprat**  
[markup-web.de](https://www.markup-web.de) • [GitHub](https://github.com/MKupi)

---

## 🪪 License

This workflow is released under the **MIT License**.  
You are free to modify and share it with attribution.
