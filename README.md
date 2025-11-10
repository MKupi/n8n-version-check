# 🧩 n8n version check & email notification

This workflow automatically checks if a **new n8n version** is available and sends an **email notification** — only when needed.  
It’s designed for self-hosted n8n instances and uses **n8n Datatables** to avoid repeated notifications for the same version.

---

## ✨ Features

- 🔍 Checks for new n8n releases via the official npm registry (`https://registry.npmjs.org/n8n/latest`)
- 🧠 Compares your **installed version** with the **latest available version**
- 💾 Stores version and email timestamp in an **n8n Datatable**
- 📧 Sends email alerts only once per version (or after a configurable time)
- ⚙️ Fully configurable check and notification intervals

---

## 🏗️ Workflow Overview

1. **Schedule Trigger** — runs the workflow at your desired interval  
   (default: every 8 hours)
2. **Shell Command** — gets the currently installed n8n version via `n8n --version`
3. **HTTP Request** — fetches the latest version from the npm registry
4. **Compare Versions (Code Node)** — compares both versions
5. **If (updateNeeded)** — checks if an update is required
6. **Upsert Row(s)** — writes the latest version into your Datatable
7. **If (send window)** — checks if an email was already sent or if the last one is older than X hours  
   (default: 8 hours)
8. **Send Email** — sends an update notification
9. **Update Row(s)** — stores the latest email timestamp in your Datatable

---

## 🧮 Required Datatable

Create a Datatable in your n8n instance (for example named `n8n update info`) with these columns:

| Column Name | Type      | Description |
|--------------|-----------|-------------|
| `n8nVersion` | string    | The version number, e.g. `1.113.2` |
| `emailSent`  | datetime  | The date/time when the last email was sent |

Then connect the Datatable nodes inside the workflow to your own table.

---

## ⚙️ Configuration

| Setting | Location | Description |
|----------|-----------|-------------|
| **Check interval** | *Schedule Trigger* | Define how often to check for updates |
| **SMTP / Email setup** | *Send email* node | Set your SMTP credentials and sender/recipient addresses |
| **Notification delay** | *If (send window)* | Default: 8 hours between notifications for the same version |

---

## 🧪 Testing

You can simulate a new update to verify the workflow works correctly:
1. Open the **“Compare versions”** code node.
2. Manually change the line  
   ```js
   const installedVersion = $('Shell Command').first().json.stdout;
   ```
   to a lower version number than your actual one, e.g.:
   ```js
   const installedVersion = '1.113.2';
   ```
3. Execute the workflow - you should receive a test email.
4. (Don't forget to change ```const installedVersion``` back)

---

## 📬 Example Email Output

**Subject:**  
> New n8n version available: 1.118.2

**Body:**
> New n8n version available!  
> Installed: 1.113.2  
> Latest: 1.118.2  
> See [release notes](https://docs.n8n.io/release-notes)

---

## 🧰 Compatibility

- n8n ≥ 1.113.2  
- Works with both **Docker** and **local Node.js** installations  
- Requires the **Datatable feature**

---

## 📄 Installation

1. Download [`n8n-version-check_notification.json`](https://raw.githubusercontent.com/MKupi/n8n-version-check/refs/heads/main/n8n-version-check_notification.json).
2. In your n8n editor, click **Import Workflow → From File**
3. Update SMTP credentials, email addresses and Datatable connection
4. Save and activate the workflow

---

## 👨‍💻 Author

**Marco Kuprat**  
[markup-web.de](https://www.markup-web.de) • [GitHub](https://github.com/MKupi)

---

## 🪪 License

This workflow is released under the **MIT License**.  
You are free to modify and share it with attribution.
