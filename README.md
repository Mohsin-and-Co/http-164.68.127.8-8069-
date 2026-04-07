# http-164.68.127.8-8069-

## Odoo Database Upgrade Guide: Upgrading to Version 19.2

This guide documents the steps to upgrade the Odoo database running at `164.68.127.8:8069` to **version 19.2**.

---

### Table of Contents

1. [Understanding Version 19.2](#understanding-version-192)
2. [Prerequisites](#prerequisites)
3. [Upgrade Path A: Already on Odoo 19.0 (Minor/Bugfix Update)](#upgrade-path-a-already-on-odoo-190-minor-update-to-192)
4. [Upgrade Path B: Coming from an Older Major Version (e.g., 16.0, 17.0, 18.0)](#upgrade-path-b-upgrading-from-an-older-major-version-to-190-then-192)
5. [Testing Checklist](#testing-checklist)
6. [Rollback Plan](#rollback-plan)
7. [Troubleshooting](#troubleshooting)

---

### Understanding Version 19.2

Odoo uses a versioning scheme where:

- **Major versions** (16.0, 17.0, 18.0, 19.0) introduce significant new features, UI changes, and schema migrations.
- **Minor versions** (19.1, 19.2, etc.) are intermediate releases within a major version that include bugfixes, security patches, and minor improvements.

**Version 19.2** is a minor release within the Odoo 19 series. The upgrade path depends on your current version:

| Current Version | Upgrade Path |
|----------------|-------------|
| Odoo 19.0 or 19.1 | Direct bugfix update to 19.2 (no database migration needed) |
| Odoo 18.0 | Upgrade to 19.0, then update to 19.2 |
| Odoo 17.0 | Upgrade to 18.0 → 19.0, then update to 19.2 |
| Odoo 16.0 | Upgrade to 17.0 → 18.0 → 19.0, then update to 19.2 |

> **Important:** You cannot skip major versions. Sequential upgrades through each major version are mandatory.

---

### Prerequisites

Before starting the upgrade process:

- [ ] **System requirements for Odoo 19:**
  - Python 3.11+
  - PostgreSQL 14+
  - Minimum 4 GB RAM, 4+ vCPU (recommended: 8 GB RAM, 8 vCPU)
- [ ] **Active Odoo Enterprise subscription** (if using Enterprise edition)
- [ ] **Full database backup** stored in a safe location
- [ ] **Custom module compatibility:** Verify all custom/third-party modules are compatible with Odoo 19.2
- [ ] **Downtime window:** Plan for 2-8 hours of downtime depending on database size

---

### Upgrade Path A: Already on Odoo 19.0 (Minor Update to 19.2)

If you are already running Odoo 19.0 or 19.1, updating to 19.2 is a **bugfix update** that does not require a database migration. Follow these steps:

#### Step 1: Create a Full Backup

```bash
# Backup the PostgreSQL database
pg_dump -Fc -f /path/to/backup/odoo_db_backup_$(date +%Y%m%d).dump YOUR_DATABASE_NAME

# Backup the Odoo filestore
cp -r /path/to/odoo/filestore /path/to/backup/filestore_backup_$(date +%Y%m%d)

# Backup your Odoo configuration
cp /etc/odoo/odoo.conf /path/to/backup/odoo.conf.backup
```

#### Step 2: Stop the Odoo Service

```bash
sudo systemctl stop odoo
```

#### Step 3: Update the Odoo Source Code

**Option A: If installed via package manager (deb/rpm):**

```bash
# For Debian/Ubuntu
sudo apt-get update
sudo apt-get install --only-upgrade odoo

# For RHEL/CentOS
sudo yum update odoo
```

**Option B: If installed from source (Git):**

```bash
cd /path/to/odoo/source
git fetch origin 19.0
git rebase --autostash origin/19.0

# If you also have the Enterprise repository:
cd /path/to/odoo/enterprise
git fetch origin 19.0
git rebase --autostash origin/19.0
```

**Option C: If installed from tarball:**

1. Download the latest Odoo 19.0 tarball from [https://www.odoo.com/page/download](https://www.odoo.com/page/download)
2. Extract and replace the existing Odoo source directory
3. Preserve your custom configuration files

**Option D: If using Docker:**

```bash
docker pull odoo:19.0
docker-compose down
docker-compose up -d
```

#### Step 4: Update Python Dependencies

```bash
pip3 install -r /path/to/odoo/requirements.txt
```

#### Step 5: Restart the Odoo Service

```bash
sudo systemctl start odoo

# Update all installed modules to pick up any changes
/path/to/odoo-bin -d YOUR_DATABASE_NAME -u all --stop-after-init
```

#### Step 6: Verify the Version

Log in to your Odoo instance and navigate to **Settings > General Settings**. The version number at the bottom of the page should now display **19.2**.

---

### Upgrade Path B: Upgrading from an Older Major Version to 19.0 (then 19.2)

If you are on Odoo 16.0, 17.0, or 18.0, you must first perform a **major version upgrade** using the official Odoo Upgrade service.

#### Step 1: Create a Full Backup

```bash
pg_dump -Fc -f /path/to/backup/odoo_db_pre_upgrade_$(date +%Y%m%d).dump YOUR_DATABASE_NAME
cp -r /path/to/odoo/filestore /path/to/backup/filestore_pre_upgrade_$(date +%Y%m%d)
```

#### Step 2: Request a Test Upgrade

**Option A: Using the Upgrade Platform Web Interface**

1. Go to [https://upgrade.odoo.com/](https://upgrade.odoo.com/)
2. Upload your database dump
3. Select the **target version** (the next major version)
4. Set purpose to **Test**
5. Submit and wait for the upgrade to complete

**Option B: Using the Command Line**

```bash
# Request a test upgrade
python <(curl -s https://upgrade.odoo.com/upgrade) test \
  -d YOUR_DATABASE_NAME \
  -t 19.0
```

> **Note:** If you are on version 16.0 or 17.0, you must upgrade sequentially (e.g., 17.0 → 18.0 → 19.0). You cannot jump directly to 19.0.

#### Step 3: Test the Upgraded Database Thoroughly

Deploy the upgraded test database and run through the [Testing Checklist](#testing-checklist) below.

#### Step 4: Upgrade Custom Modules

If you have custom or third-party modules:

1. Contact the module developers for 19.0-compatible versions
2. Test each module in the upgraded test environment
3. Use the [Upgrade a customized database](https://www.odoo.com/documentation/19.0/developer/howtos/upgrade_custom_db.html) guide for in-house modules

#### Step 5: Perform the Production Upgrade

Once testing is complete and all issues are resolved:

**Option A: Using the Upgrade Platform**

1. Go to [https://upgrade.odoo.com/](https://upgrade.odoo.com/)
2. Upload your production database dump
3. Set purpose to **Production**
4. Download the upgraded dump once complete
5. Restore it to your server

**Option B: Using the Command Line**

```bash
# Production upgrade
python <(curl -s https://upgrade.odoo.com/upgrade) production \
  -d YOUR_DATABASE_NAME \
  -t 19.0
```

#### Step 6: Restore the Upgraded Database

```bash
# Stop Odoo
sudo systemctl stop odoo

# Drop the old database (MAKE SURE YOU HAVE A BACKUP)
dropdb YOUR_DATABASE_NAME

# Restore the upgraded dump
pg_restore -d YOUR_DATABASE_NAME /path/to/upgraded_dump.dump

# Start Odoo with the new 19.0 source code
sudo systemctl start odoo
```

#### Step 7: Apply the 19.2 Bugfix Update

After the major version upgrade to 19.0 is complete, follow the steps in [Upgrade Path A](#upgrade-path-a-already-on-odoo-190-minor-update-to-192) to apply the 19.2 bugfix update.

---

### Testing Checklist

After upgrading, verify the following:

- [ ] All standard views display correctly
- [ ] Reports generate properly (invoices, sales orders, purchase orders)
- [ ] Sales workflow: create quote → confirm → deliver → invoice
- [ ] Purchase workflow: create PO → receive → bill
- [ ] Accounting: journal entries, bank reconciliation, tax calculations
- [ ] Inventory: stock moves, delivery orders, routes
- [ ] Website/eCommerce pages load correctly (if applicable)
- [ ] Email templates render properly
- [ ] Scheduled/automated actions run as expected
- [ ] Custom modules function correctly
- [ ] Search filters and saved views are intact
- [ ] Data exports work as expected
- [ ] User permissions and access rights are preserved
- [ ] External integrations (APIs, EDI) remain functional

---

### Rollback Plan

If the upgrade fails or critical issues are found:

```bash
# Stop Odoo
sudo systemctl stop odoo

# Restore the pre-upgrade database
dropdb YOUR_DATABASE_NAME
createdb YOUR_DATABASE_NAME
pg_restore -d YOUR_DATABASE_NAME /path/to/backup/odoo_db_pre_upgrade.dump

# Restore the filestore
rm -rf /path/to/odoo/filestore/YOUR_DATABASE_NAME
cp -r /path/to/backup/filestore_pre_upgrade /path/to/odoo/filestore/YOUR_DATABASE_NAME

# Revert to the previous Odoo source code version
# (restore from backup or git checkout the previous version)

# Restart Odoo
sudo systemctl start odoo
```

---

### Troubleshooting

| Issue | Solution |
|-------|----------|
| `Module not found` errors after upgrade | Run `odoo-bin -u all -d YOUR_DATABASE_NAME --stop-after-init` to update all modules |
| Custom module incompatibility | Contact the module maintainer for an updated version, or disable the module temporarily |
| PostgreSQL version too old | Upgrade PostgreSQL to 14+ before upgrading Odoo |
| Python version incompatible | Install Python 3.11+ and recreate your virtual environment |
| Upgrade script fails on large database | Ensure sufficient disk space (2-3x database size) and RAM |
| Views or reports look different | This is expected; review the [Odoo 19 release notes](https://www.odoo.com/odoo-19) for UI changes |

### Useful Links

- [Official Odoo Upgrade Documentation](https://www.odoo.com/documentation/19.0/administration/upgrade.html)
- [Odoo Upgrade Platform](https://upgrade.odoo.com/)
- [Bugfix Update Guide (On-Premise)](https://www.odoo.com/documentation/19.0/administration/on_premise/update.html)
- [Odoo 19 Release Notes](https://www.odoo.com/odoo-19)
- [Odoo Support (Upgrade Issues)](https://www.odoo.com/help?stage=migration)
