# Connection Problems

[Home](../../README.md) > [Troubleshooting](./README.md) > Connection Problems

---

Work from the outside in: computer, network, driver, sign-in, permissions, then the workflow. *Written December 2026. Error wording varies by driver and version.*

---

## Five-Minute Check

| Step | Test | If it fails |
|------|------|-------------|
| 1 | Can you reach the server at all? In PowerShell: `Test-NetConnection myserver -Port 1433` | VPN, firewall, or wrong name. Go to IT |
| 2 | Can you sign in with another tool (SSMS, pgAdmin, Excel)? | Account problem, not Alteryx |
| 3 | Does the test button work in **ODBC Data Sources (64-bit)**? | Driver or settings |
| 4 | Does `SELECT 1` work in Input Data? | Designer's connection |
| 5 | Does your real query work? | Permissions or SQL |

Default ports: SQL Server 1433, PostgreSQL 5432, MySQL 3306, Oracle 1521. Yours may differ. Snowflake and most APIs use 443.

---

## Database Errors

### Driver not found
- Install the **64-bit** driver. 32-bit database connections are no longer supported
- The driver name in the connection string must match the name in the ODBC list exactly
- Restart Designer after installing

### It stopped working after an upgrade
- **OLE DB:** Alteryx lists December 2026 as end of life for its SQL Server, Oracle, and DB2 OLE DB connectors. Move to ODBC. See [Data Connections](../02-Core-Concepts/02-Data-Connections.md)
- **ODBC Driver 18 for SQL Server encrypts by default**, and rejects a server certificate it does not trust. The right fix is a trusted certificate on the server. `TrustServerCertificate=Yes` turns off the check that you are talking to the real server, so use it only if IT agrees

### Login failed
- Windows sign-in or a database account? They are set up differently
- Has the password expired or changed? Update it in Data Connection Manager or the ODBC source
- **Stop after two or three tries.** A scheduled workflow with an old password can lock the account

### Table not found, or permission denied
- Use the full name: `Database.Schema.Table`
- PostgreSQL and Snowflake treat upper and lower case in quoted names as different
- Reading, writing, and creating tables are separate permissions. In-Database tools usually need CREATE to stream data in

### Timeout
- Run the query in a database tool. If it is slow there, fix the query
- Ask whether the table is locked
- A connection that drops after the same number of minutes each time suggests a firewall or VPN limit

---

## File Problems

| Symptom | Cause and fix |
|---------|---------------|
| Works for you, not for others or Server | Mapped drive. Use `\\server\share\...` |
| File in use | Someone has it open, or two outputs write to it at once |
| Path not found, but you can see it | Relative path, or the file is online only (OneDrive). Set it to *Always keep on this device* |
| Accents show as `Ã©` | Wrong code page. For most modern files, choose UTF-8 |
| Text is cut off | Field length too short. Raise it in Input Data |
| Excel range or sheet not found | The sheet was renamed, or a name has a trailing space |
| Some files in a wildcard are missing | Different layout, so they were skipped with only a warning |

---

## API Problems

| Symptom | Look at |
|---------|---------|
| 401 or 403 | Expired token, wrong header, or missing permission |
| 407 | Your company's proxy wants a sign-in. Ask IT |
| 429 | Too many calls. Slow down |
| HTML in place of JSON | A login or error page. Read the first 200 characters of `DownloadData` |
| Certificate error | Often a company security tool. IT must install the certificate. Do not turn off the check |
| Works in Postman, not in Designer | Compare headers, and check whether the address is being encoded twice |

See [API Integration](../04-Advanced-Topics/02-API-Integration.md).

---

## It Works in Designer but Not on Server

Server is another computer with another account. Check, in this order:
1. Can the **run account** reach the file or database?
2. Is the same driver installed there, with the same name?
3. Do the ODBC sources exist as **System** DSNs? A *User* DSN belongs only to you
4. Are the credentials shared with, or saved for, the account that runs it?
5. Does the run mode allow the tools you use?

See [Server and Scheduling](../04-Advanced-Topics/05-Server-Scheduling.md).

---

## Asking for Help

Include: Designer version, driver name and version, the exact error text, when it last worked, and what you tested above.

**Leave out passwords, tokens, and full connection strings,** and check screenshots for them. Do not post server names or customer data on a public forum.

---

[← Performance Issues](02-Performance-Issues.md) | [Next: Debugging →](04-Debugging.md)
