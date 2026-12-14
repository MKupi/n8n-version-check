# n8n version check & email notification

This workflow checks a self-hosted n8n 3 instance against the official [n8nio/n8n Docker image](https://hub.docker.com/r/n8nio/n8n/tags). When `latest` points to a newer version, it sends an email with both version numbers and a link to the corresponding GitHub release. It never installs updates and requires no AI service.

By default, the workflow **checks hourly**. It sends the first notification for each new version immediately and repeats it only when the previous email for that version is **more than eight hours old**.

## Requirements

- A self-hosted n8n 3 instance with the **Execute Command** node available. The **Shell Command** step must be able to run `n8n --version` in the environment where the workflow executes.
- HTTPS access to `hub.docker.com`. The workflow checks that the image includes a matching Linux/ARM64 build, even if the host uses another architecture.
- An n8n data table and SMTP credentials.

## Installation

1. Open [the workflow JSON](./n8n-version-check_notification.json) on the branch you want to use and download the raw file.
2. In the n8n editor, choose **Import from File** and select the downloaded JSON. Leave the workflow unpublished during setup.
3. Create a data table, for example `n8n update info`, with the two columns below. Select that same table in **Upsert row(s)** and **Update row(s)**. Check that both nodes match rows by `n8nVersion`.
4. In **Send email**, select your SMTP credentials and replace the sender and recipient placeholders.
5. Test the comparison as described below, then publish the workflow to enable scheduled checks.

| Column | Type | Purpose |
| --- | --- | --- |
| `n8nVersion` | String | Release number, for example `3.5.8` |
| `emailSent` | Date (date and time) | Time of the last successful SMTP submission for that version. Leave empty for a new row. |

## How the check works

1. **Shell Command** reads the installed version. **HTTP Request** retrieves the [latest tag](https://hub.docker.com/v2/namespaces/n8nio/repositories/n8n/tags/latest) from Docker Hub.
2. **Docker tags** reads up to 100 tags per page until a numeric version tag matches the image digest, the results end, or 100 pages have been requested.
3. **Compare versions** checks the Linux/ARM64 digest and compares major, minor and patch numbers in order. It ignores build and prerelease tags. If the installed version is equal or newer, the workflow stops here.
4. **Upsert row(s)** finds or creates the release row. **If (send window)** checks its timestamp. After SMTP accepts the email, **Update row(s)** records the send time.

Both HTTP nodes use a 20-second request timeout and allow up to three attempts, five seconds apart. Missing or conflicting version matches in the retrieved pages, invalid version data and mismatched ARM64 images stop the run with an error. Check the failed node in **Executions** for details.

## Timing

- Change **Schedule Trigger** to adjust how often the check runs.
- In **If (send window)**, change the hours in `$now.minus({hours: 8})` to adjust the reminder interval. Reminders are evaluated at the next scheduled check.
- Avoid starting a manual run while a scheduled check is in progress. Both runs could read the same timestamp before either updates it and send duplicate emails.

## Test without sending email

Select **Compare versions** and use **Execute step** to run that node and its inputs. Check the output fields `installedVersion`, `latestVersion` and `updateNeeded`. Stop there to leave the data table untouched.

For a simulated update, pin a single output item on **Shell Command** with `stdout` set to `1.0.0`, then execute **Compare versions** again. Expect `updateNeeded` to be `true` for a newer release. Remove the pinned data before publishing. Running the entire workflow can write to the table and send a real email.

## Example email

**Subject:** New n8n version available: 3.5.8

> **New n8n version available!**\
> A new n8n release is available.\
> Installed: 3.5.6\
> Latest: 3.5.8\
> See [release notes](https://github.com/n8n-io/n8n/releases/tag/n8n%403.5.8)

## 👨‍💻 Author

**Marco Kuprat**  
[markup-web.de](https://www.markup-web.de) • [GitHub](https://github.com/MKupi)

---

## 🪪 License

This workflow is released under the **MIT License**.  
You are free to modify and share it with attribution.
