# Installation & Setup

[Home](../../README.md) > [Getting Started](./README.md) > Installation

---

## System Requirements

*For current releases, as of December 2026. Source: [Designer System Requirements](https://help.alteryx.com/designer/current/en/system-requirements.html).*

### Minimum Requirements
| Component | Requirement |
|-----------|-------------|
| **Operating System** | Windows 11 (64-bit). Windows 10 is not supported from Designer 2025.2. 32-bit and ARM are not supported |
| **Processor** | 4 cores, 2.5 GHz or faster |
| **RAM** | 8 GB minimum |
| **Storage** | 500 GB to 1 TB |

For Windows Server, check the requirements page for your exact Designer or [Alteryx One app](https://help.alteryx.com/platform/en/alteryx-one-app/system-requirements.html) version.

### Recommended for High Performance
| Component | Recommendation |
|-----------|----------------|
| **RAM** | 16 GB or more |
| **Storage** | SSD, with plenty of free space for temporary files |

### Supported Versions
Alteryx stops supporting each release after a set date. As of December 2026, the supported Designer releases include 2025.1 (to May 13, 2027), 2025.2 (to December 3, 2027), 2026.1 (to May 7, 2028), and 2026.3 (to October 14, 2028), the most recent. Release 2024.1 and earlier are out of support. Check the [version support policy](https://help.alteryx.com/release-notes/en/version-support-policy.html) before you install or upgrade.

### Important Notes
- Alteryx Designer runs **only on Windows**
- Mac users need a Windows 11 x64 environment or a cloud option. On Apple silicon Macs, Parallels and similar products run the ARM version of Windows, which is not supported
- More RAM = better performance with large datasets
- SSD storage significantly improves workflow speed

---

## Download Options

### 1. Free Trial
Alteryx offers a 30-day trial through Alteryx One (as of December 2026):
1. Read the current terms on the [Alteryx One trial page](https://help.alteryx.com/platform/en/getting-started-with-alteryx-one/alteryx-one-trial.html)
2. Sign up for an Alteryx One account
3. Install Designer through the Alteryx One app
4. Sign in. The trial does not use a license key, and offline activation and Support access are not included

### 2. Licensed Version
If your organization has Alteryx licenses:
1. Contact your IT department or Alteryx administrator
2. Obtain access through Alteryx One, or an installer and license key
3. Follow enterprise installation procedures

### 3. Nonprofit Programs
Alteryx has offered nonprofit licensing in the past. We could not confirm the current terms, so ask Alteryx directly.

### 4. Academic Program
The SparkED program offers free licenses to eligible students and educators:
- Visit [alteryx.com/sparked](https://www.alteryx.com/sparked) for current eligibility and terms

---

## Installation Steps

**From Designer 2026.1, you install and upgrade Designer through the Alteryx One Windows app.** There is no separate Designer installer. Sign in to the app and follow its prompts, or see [Download and Install](https://help.alteryx.com/platform/en/platform/license-and-activate-with-alteryx-one/download-and-install-a-product.html). The steps below describe the standalone installer used by earlier releases.

### Step 1: Run the Installer
1. Download the installer only from Alteryx or your IT department
2. Double-click the `.exe` file
3. If Windows shows a security warning, check that the publisher is Alteryx, Inc. If it is not, or shows as unknown, stop and ask IT. Do not click past the warning
4. Accept the license agreement

### Step 2: Choose Installation Type
- **Typical** - Recommended for most users (installs all features)
- **Custom** - Choose specific components to install

### Step 3: Select Installation Location
Default: `C:\Program Files\Alteryx\`

Considerations:
- Use the default unless you have specific requirements
- Ensure the drive has sufficient space
- Avoid network drives for installation

### Step 4: Complete Installation
1. Click **Install**
2. Wait for installation to complete (time varies by computer)
3. Click **Finish**

---

## Activation

How you activate depends on your release and license type.

### Sign In with Alteryx One
From Designer 2026.3, no separate activation is needed when you launch Designer from a signed-in Alteryx One app.

### License Key Activation
1. Launch Alteryx Designer
2. Go to **Options** > **Manage Licenses** > **Activate New License**
3. Enter your license key and follow the prompts

### Offline Activation
If your computer doesn't have internet access, use the **Activate with File** option in the same place. Follow the current steps in [Manage Licenses in Alteryx Designer](https://help.alteryx.com/platform/en/license-and-activate/license-and-activate-with-license-keys/manage/manage-licenses-in-alteryx-designer.html).

### Trial Activation
Trials run through your Alteryx One sign-in. They do not come with a license key.

---

## Post-Installation Setup

### Configure User Settings
Go to **Options** > **User Settings** > **Edit User Settings**

**Recommended settings:**

#### Defaults Tab
- **Temporary Directory**: Use an SSD location with plenty of free space if available
- **Memory Limit**: Leave at the default unless you have a specific reason to change it

*Tab names and options vary by version. See [User Settings](https://help.alteryx.com/designer/current/en/get-started/user-settings.html).*

### Install Data Drivers
For database connectivity, install appropriate drivers:

| Database | Driver Needed |
|----------|---------------|
| SQL Server | Current Microsoft ODBC Driver for SQL Server |
| Oracle | Oracle client or ODBC driver |
| PostgreSQL | PostgreSQL ODBC Driver |
| MySQL | MySQL ODBC Connector |
| Snowflake | Snowflake ODBC Driver |

Use 64-bit drivers. Alteryx ended support for 32-bit database connections in 2021. The SQL Server, Oracle, and DB2 **OLE DB** connectors reach end of life in December 2026, so use ODBC or another supported option for new work ([Alteryx SQL Server page](https://help.alteryx.com/current/en/designer/data-sources/microsoft-sql-server-2012,-2014,-2016,-2019,-and-2022.html)).

### Configure Proxy Settings (If Required)
For corporate networks with proxy servers:
1. Go to **Options** > **User Settings** > **Edit User Settings**
2. Navigate to **Proxy** tab
3. Enter proxy server details

---

## Verify Installation

### Test Basic Functionality
1. Launch Alteryx Designer
2. Drag an **Input Data** tool to the canvas
3. Browse to any CSV or Excel file
4. Run the workflow (Ctrl+R)
5. Verify data appears in the Results window

### Check Tool Availability
1. Go to the Tool Palette
2. Ensure all tool categories are visible
3. Search for "Formula" - tool should appear

---

## Common Installation Issues

### Issue: Installation Fails
**Solutions:**
- Check whether you need administrator rights, and ask IT if you do not have them
- Ask IT whether security software is blocking the install, and have them add an exception. Do not turn off antivirus protection yourself
- Ensure sufficient disk space
- Check Windows Event Viewer for errors

### Issue: License Activation Fails
**Solutions:**
- Verify license key is correct (no extra spaces)
- Check internet connectivity
- Ensure firewall allows Alteryx traffic
- Contact your Alteryx administrator

### Issue: Tools Missing
**Solutions:**
- Re-run installer and select **Repair**
- Ensure you have the correct Alteryx product (Designer vs. Server)
- Predictive tools and the R Tool need a [separate Predictive Tools install](https://help.alteryx.com/designer/current/en/tools/developer/r-tool.html) that matches your Designer version
- Some tools or data packages need an additional license

### Issue: Slow Performance After Install
**Solutions:**
- Move temp directory to SSD
- Close unnecessary background applications
- Check Alteryx system requirements

---

## Updating Alteryx

### Check for Updates
From 2026.1, upgrade through the Alteryx One app. In earlier releases, go to **Help** > **Check for Updates**. On a managed computer, ask IT first.

### Update Best Practices
1. **Backup workflows** before updating
2. **Test critical workflows** after updating
3. **Read release notes** for breaking changes
4. **Coordinate with team** if sharing workflows
5. **Check custom Python tools before moving to 2026.1 or later.** That release moved to Python 3.13, and tools built for Python 3.10 must be rebuilt ([Python 3.13 FAQ](https://knowledge.alteryx.com/index/s/article/Python-313-Upgrade-FAQ))
6. **Check your Server version** before upgrading Designer if you publish workflows to Server

### Version Compatibility
- Workflows created in newer versions may not open in older versions
- Alteryx generally maintains backward compatibility
- Test workflows after major version updates

---

## Multiple Version Installation

For the standalone installers, Alteryx documents running two versions side by side as **one Admin install plus one Non-Admin install**. A second install of the same type replaces the first. See [Install Two Versions of Designer on the Same Machine](https://help.alteryx.com/current/en/license-and-activate/license-and-activate-with-license-keys/install/install-two-versions-of-designer-on-the-same-machine.html).

- Useful for testing workflows across versions
- Both versions share the computer's memory and processor
- Be aware of which version opens .yxmd files by default
- We could not confirm whether the same approach applies to installs through the Alteryx One app

---

## Uninstallation

### Standard Uninstall
1. Go to **Windows Settings** > **Apps**
2. Find **Alteryx Designer**
3. Click **Uninstall**

### Complete Removal
For complete removal including settings:

**Warning:** These folders can hold saved connections, licensing data, and, on a computer running Server or the scheduler, schedules and stored workflows. Back up anything you need, and do not do this on a Server or shared computer without your administrator.

1. Uninstall via Windows
2. Delete: `C:\Users\[Username]\AppData\Roaming\Alteryx`
3. Delete: `C:\ProgramData\Alteryx` (requires admin rights)

---

## Next Steps

After successful installation:
1. [Learn the Alteryx Interface →](03-Interface-Overview.md)
2. [Build Your First Workflow →](04-First-Workflow.md)

---

## Additional Resources

- [Alteryx System Requirements (Official)](https://help.alteryx.com/designer/current/en/system-requirements.html)
- [Alteryx Community](https://community.alteryx.com/) - search for your installation issue
