# ImpTrax SQL Toolbelt

**SQL Server scripts and exports on your Windows PC. No cloud account required.**

ImpTrax SQL Toolbelt helps you save database connections, deploy batches of SQL files, generate object scripts from a live database, and export DACPAC or BACPAC packages. The work runs on this computer. Connection details, settings, and the SQL file list stay here.

Use the internet to download the installer and to check for application updates.

### [⬇️ Download the latest Windows x64 installer](https://github.com/ImpTrax/SqlToolbelt-Releases/releases/latest/download/ImpTraxSqlToolbelt-x64.exe)

&nbsp;

<p align="center">
  <img src="Screenshots/deploy-progress.png" width="1035" alt="Deploy SQL Scripts mid-run with green success icons, a spinner on the current file, and Deployed 5 of 15 scripts" />
</p>

## What you need

- A 64-bit Windows PC
- Network access to the SQL Server instances you work with
- Free disk space for generated scripts and export files
- An internet connection to download the installer and optional updates

The installer does not need administrator rights. It adds a Start menu entry and a desktop shortcut named **ImpTrax SQL Toolbelt**. The window is designed for at least **1280 × 720** pixels.

## Install and open the app

1. Download and run the installer, then open **ImpTrax SQL Toolbelt**.
2. Collapse or expand the sidebar with the menu control at the top when you need more room for long file lists.
3. Click the version line at the bottom of the sidebar to open **About** for updates and the software license.

An upgrade keeps your saved connections, settings, and SQL file list. User data lives outside the installation folder under `%LocalAppData%\ImpTrax\ImpTraxSqlToolbelt\`.

## Save a database connection first

Deploy, generate, and export all use the same saved connections. Add at least one before you use the other tools.

1. Open **Database Connections** in the sidebar.
2. Select **Add New Connection**.
3. Enter a **Connection Name** you will recognize in the dropdowns on other pages.
4. Choose how to connect:
   - **Use below connection info** — enter the server and database names. Leave **SQL Authentication** unchecked to use your Windows account. To use a SQL Server login, check it and enter your username and password.
   - **Use below Connection String** — paste the full connection string, including the database name. The app uses the encryption settings in that string.
5. For individual connection details, start with **Encryption** set to **Mandatory** and **Trust server certificate** unchecked. Select **Test**.
6. When you see **Connection successful!**, select **Save**.

### If Mandatory encryption fails on a local server

Local development servers often use a self-signed certificate or a certificate whose name does not match `localhost`. In either case, **Mandatory** can fail because Windows cannot verify the server's identity. Check the error first. For a certificate error, use the server name on the certificate and ask your administrator to configure a trusted certificate. For a login or network error, check the credentials and server address.

- **Trust server certificate** keeps encryption with **Mandatory** but skips certificate validation. Use it only if you trust the server and understand the risk of connecting without verifying its identity.
- **Optional** allows unencrypted traffic. If the server does not require encryption, queries and results travel unencrypted after login. Use it at your own risk, only for isolated local testing with non-sensitive data.

The screenshots show a local `TestDB` example. The first shows the default **Mandatory** setting. The second shows a successful test with **Optional**. A successful test confirms connectivity.

<p align="center">
  <img src="Screenshots/connections-add.png" width="1035" alt="Add New Connection form with server localhost, database TestDB, Windows authentication, and Encryption set to Mandatory" />
</p>

<p align="center">
  <img src="Screenshots/connections-test.png" width="1035" alt="Local TestDB connection with Optional encryption and a Connection successful banner" />
</p>

Saved connections appear in the list. Use **Edit** or **Delete** to change them later. Connection profiles, including passwords, are stored in an encrypted local database under your user data folder.

<p align="center">
  <img src="Screenshots/connections-list.png" width="1035" alt="Database Connections page with a saved TestDB connection and Edit and Delete actions" />
</p>

## Deploy SQL scripts

Use **Deploy SQL Scripts** to run many `.sql` files against one database in a controlled batch.

1. Choose a **Database Connections** profile from the dropdown.
2. Use **Add Files** to pick individual scripts or **Add Folder** to add files from one folder. Add subfolders separately. The app remembers your file list between sessions.
3. If your filenames start with numbers, such as `01_Tables.sql`, `02_Data.sql`, and `03_Procedures.sql`, click the **File Name** column heading to sort them. Click again if needed to put the lowest number first. **Scripts run in the order shown on screen.** Check the order before deploying.
4. Check the boxes in the **Select** column and choose **Deploy Selected**. To run every file in the list, choose **Deploy All**.
5. Watch the status icons and **Deployed On** timestamps. Use **Cancel** to stop a running batch. **Clear** removes files from the list and leaves them on disk.

**A failed script does not stop the batch.** Later scripts can still run. Check which files succeeded before retrying. Hover over a status icon to see the result, fix the problem, then select only the files that need another run.

<p align="center">
  <img src="Screenshots/deploy-progress.png" width="1035" alt="Deploy SQL Scripts mid-run with green success icons, a spinner on the current file, and Deployed 5 of 15 scripts" />
</p>

<p align="center">
  <img src="Screenshots/deploy-almost-done.png" width="1035" alt="Deploy SQL Scripts near completion with Deployed 14 of 15 scripts and the last file still running" />
</p>

| Status | Meaning |
| --- | --- |
| Pending (dotted icon) | Waiting in the queue |
| In progress (spinner) | Currently executing on the server |
| Success (checkmark) | Finished; **Deployed On** shows the time |
| Failure | Shown in the row; fix the script or connection and deploy again |

## Generate SQL scripts

**Generate SQL Scripts** writes object scripts from the connected database to `.sql` files on disk.

1. Pick a **Database Connections** profile.
2. Check the object types you need: stored procedures, functions, tables, views, synonyms, triggers, and indexes.
3. Choose a scripting mode for each selected type. The options vary by object type.
   - **Create** writes a script to create a new object. Use it for tables that do not yet exist in the target database.
   - **Create or Alter** creates the object if it is missing or updates its definition if it already exists. Use it for supported objects such as stored procedures.
   - **Drop if Exists + Create** writes a script that drops the existing object before recreating it. **Running this script for a table deletes its data.** Dependencies can also prevent the drop. The screenshots show this option selected for tables.
4. Turn on **Ask for output folder** to choose a folder each time. Otherwise, the app uses the default folder from **Settings** and creates a subfolder named for the connection and date.
5. Select **Generate Scripts**. Watch the progress bar, object count, **Latest file** path, and output folder.

Generating scripts only writes files. Review the SQL before deploying it. **Existing scripts with the same filenames are overwritten.** To keep an earlier set, choose a new output folder.

<p align="center">
  <img src="Screenshots/generate-progress.png" width="1035" alt="Generate SQL Scripts with Create or Alter for stored procedures, Drop if Exists + Create for tables, and 4 of 25 objects scripted" />
</p>

<p align="center">
  <img src="Screenshots/generate-complete.png" width="1035" alt="Generate SQL Scripts finished with Scripted 25 of 25 objects and Generated 25 script files" />
</p>

## Database export

**Database Export** builds a portable package using a separate worker process so large exports stay responsive in the window.

1. Choose a **Database Connections** profile.
2. Select an **Export Type**:
   - **DACPAC (Schema Only)** — structure without data
   - **BACPAC (Schema + Data)** — structure and data
3. Leave **Use default output path** checked to save a timestamped package in the folder set in **Settings**. To choose a different location, clear the checkbox and select **Browse**.
4. Check the **Output File** path before selecting **Export**. **Choose a new filename to keep an earlier export.** The worker deletes an existing file at the selected path before writing the new package, even if the export later fails.
5. Wait for **Database export completed**. Select **OK** or let the notification close automatically. Use **Cancel** to stop an export in progress.

<p align="center">
  <img src="Screenshots/export-progress.png" width="1035" alt="Database Export exporting a BACPAC while processing table dbo.Suppliers" />
</p>

<p align="center">
  <img src="Screenshots/export-complete.png" width="1035" alt="Database Export completed dialog for a BACPAC Schema plus Data export" />
</p>

## Settings

Open **Settings** in the sidebar footer and select **Save** when you are done.

<p align="center">
  <img src="Screenshots/settings.png" width="1035" alt="Settings page with SQL file extensions, a 200 millisecond deploy delay, the default script folder, Light Theme, and the Danger zone reset control" />
</p>

| Area | What it does |
| --- | --- |
| File extensions recognized as SQL files | Controls which extensions appear when you add scripts for deploy |
| Delay between SQL scripts | Pause between files during deploy, from 0 to 3000 milliseconds |
| Folder for saving generated SQL scripts | Default output directory for **Generate SQL Scripts** |
| Application Theme | **Light Theme** or **Acrylic Theme** |
| Danger zone | **Reset app data** restores the application to its default state |

**Reset app data** permanently removes saved connections and passwords, the SQL file list, application settings, and the app’s encryption key in Windows Credential Manager. Your SQL files, exported packages, and SQL Server databases stay intact.

1. Finish any running SQL operations and close other instances of the app.
2. In **Settings**, select **Reset app data** under **Danger zone**.
3. Review the warning. Select **Cancel** to keep your data or **Reset and restart** to proceed.
4. The app restarts with default settings, empty lists, and a new encryption key. Add your connections again before using the SQL tools.

## Updates

The app checks for updates shortly after startup and every 30 minutes. To check manually, click the version at the bottom of the sidebar to open **About**, then select **Check for updates**.

When a newer release is available, the app downloads and verifies the installer automatically. During the download, **About** shows the percentage and a progress bar. A green **Update** pill appears beside the version when the installer is ready. If the sidebar is collapsed, look for a green dot on the About icon.

Finish any running SQL work and save your changes. Select **Update to** followed by the version number to install the update and restart the app. Your saved connections, settings, and SQL file list are preserved.

## Privacy and data

ImpTrax SQL Toolbelt does not send your SQL, connection strings, or database contents to ImpTrax. The app connects to GitHub for the update manifest and installer. It connects to your SQL Server instances when you test a connection, deploy files, generate scripts, or export a database.

## If something goes wrong

**ImpTrax SQL Toolbelt cannot connect to SQL Server.** Run **Test** on **Database Connections**. Check the server and database names, login, and firewall. For a certificate error, see [If Mandatory encryption fails on a local server](#if-mandatory-encryption-fails-on-a-local-server).

**Deploy fails on one file.** Hover over the status icon to read the error. Check whether part of the script already ran, then correct the script and use **Deploy Selected** to retry only the affected files.

**Generate scripts or export never finishes.** Use **Cancel**, confirm nothing else is locking the database, and try again. Large BACPAC exports need enough disk space and time.

**The update button does not offer a new version.** Select **Check for updates** in **About**. If the app says you are up to date, no newer version is available. If the check fails, confirm you can reach GitHub and retry.

**The app says to finish SQL work before updating.** Wait until deploy, generate, or export completes, or cancel it, then run the update.

---

Copyright © ImpTrax Corporation. See **About** in the app for the full software license.
