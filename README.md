# Odoo Database Upgrade to Version 19.2

> Odoo instance: `http://164.68.127.8:8069/`

## Overview

This guide covers upgrading your Odoo database to **version 19.2** (a minor/SaaS release). The upgrade method depends on your hosting type: **Odoo Online**, **Odoo.sh**, or **On-Premise**.

Odoo 19.2 is a minor (SaaS) version. Minor versions are released approximately every two months. If your database is already on Odoo 19.0 or 19.1, this is a minor-version upgrade. If you are coming from an older major version (e.g., 16.0, 17.0, 18.0), you need a major-version upgrade first to 19.0 and then to 19.2.

---

## Prerequisites

- **Odoo Enterprise subscription** (required to use the upgrade service)
- **Full database backup** before starting
- PostgreSQL 14+
- Python 3.11+
- Minimum 4 GB RAM (8 GB recommended)
- 4+ vCPU (8 vCPU recommended)

---

## Step 1: Back Up Your Database

Always create a full backup before any upgrade:

```bash
pg_dump -Fc -f /path/to/backup/mydb_backup_$(date +%Y%m%d).dump <your_database_name>
```

Or use the Odoo database manager at `http://164.68.127.8:8069/web/database/manager` to download a backup (if not disabled for security).

---

## Step 2: Choose Your Upgrade Method

### Option A: Odoo Online

1. Open the [database manager](https://www.odoo.com/my/databases)
2. Select your database and click **Manage**
3. Click **Upgrade** in the Database section
4. In the popup:
   - Select **saas-19.2** as the target version
   - Enter the **email** to receive notification
   - Set **Purpose** to **Test** (first time) or **Production** (final upgrade)
5. Click **Upgrade**

### Option B: Odoo.sh

1. Go to your [Odoo.sh project](https://www.odoo.sh/project)
2. Navigate to the **Upgrade** tab
3. Select **saas-19.2** as the target version
4. Click the upgrade button on a **staging** branch first to test
5. Once validated, trigger the upgrade on the **production** branch

### Option C: On-Premise (Command Line) — Recommended for `http://164.68.127.8:8069/`

This is the most likely method for your setup. Run the upgrade command directly on the server hosting the database.

#### Test Upgrade (do this first!)

```bash
python <(curl -s https://upgrade.odoo.com/upgrade) test \
  -d <your_database_name> \
  -t saas-19.2
```

#### Production Upgrade (after testing is complete)

```bash
python <(curl -s https://upgrade.odoo.com/upgrade) production \
  -d <your_database_name> \
  -t saas-19.2
```

#### Useful Commands

```bash
# View general help
python <(curl -s https://upgrade.odoo.com/upgrade) --help

# View help for the test command
python <(curl -s https://upgrade.odoo.com/upgrade) test --help

# View help for the production command
python <(curl -s https://upgrade.odoo.com/upgrade) production --help
```

**Advantages of the command-line approach:**
- Faster upload and download
- Parallelized dump and restore
- Real-time log visibility
- Resumable if interrupted

---

## Step 3: Update the Odoo Source Code

After the database is upgraded, you must also update the Odoo server code to match version 19.2.

### If installed via package (deb/rpm)

Download and install the latest 19.2 package from [odoo.com/page/download](https://www.odoo.com/page/download), then restart:

```bash
sudo systemctl restart odoo
```

### If installed via Git

```bash
cd /path/to/odoo
git fetch origin
git checkout saas-19.2
git pull origin saas-19.2

# If you have the Enterprise repo:
cd /path/to/enterprise
git fetch origin
git checkout saas-19.2
git pull origin saas-19.2

# Restart the service
sudo systemctl restart odoo
```

### If installed via Docker

Update your `docker-compose.yml` to use the `odoo:19.2` image tag and restart:

```bash
docker compose pull
docker compose down
docker compose up -d
```

---

## Step 4: Test the Upgraded Database

Thoroughly test before going to production. Key areas to verify:

### Basic Checklist

- [ ] Views display correctly
- [ ] Reports generate properly (invoices, sales orders, etc.)
- [ ] Website pages work correctly
- [ ] Records can be created and modified (sales orders, invoices, contacts, etc.)
- [ ] Mail templates work
- [ ] Translations are preserved
- [ ] Search filters are intact
- [ ] Data exports work

### End-to-End Testing

- [ ] Purchase workflow (Purchase app)
- [ ] Inventory reception and shipping routes (Inventory app)
- [ ] Sales workflow (Sales app)
- [ ] Invoice validation and credit notes (Accounting app)
- [ ] Online orders through website (eCommerce)
- [ ] Integrations with external software (EDI, APIs)
- [ ] Automated actions and server actions
- [ ] Scheduled actions

---

## Step 5: Upgrade Production

Once testing is complete and you are confident:

1. **Schedule downtime** — the database will be unavailable during the upgrade
2. Plan for a low-traffic period
3. Take a fresh backup
4. Run the production upgrade command (Option C above, with `production` instead of `test`)
5. Update the Odoo source code on the server (Step 3)
6. Restart the Odoo service
7. Verify the instance is running at `http://164.68.127.8:8069/`

---

## Custom Modules

If your database has custom modules:

1. Custom modules **must** be compatible with 19.2 before the upgrade
2. Upgrade custom module source code in parallel with the database upgrade request
3. Migration scripts follow the pattern: `$module/migrations/$version/pre-*.py`, `post-*.py`, `end-*.py`
4. See: [Upgrade a customized database](https://www.odoo.com/documentation/saas-19.2/developer/howtos/upgrade_custom_db.html)

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Upgrade fails | Check logs, report to [Odoo Support](https://www.odoo.com/help?stage=migration) |
| Custom module incompatible | Update module code for 19.2 compatibility first |
| Views broken after upgrade | Clear browser cache, check for deactivated views |
| Performance issues | Run `REINDEX DATABASE <dbname>;` and `VACUUM ANALYZE;` in PostgreSQL |
| Scheduled actions not running | Re-enable them (they are disabled in test databases) |

---

## Useful Links

- [Odoo 19.2 Upgrade Documentation](https://www.odoo.com/documentation/saas-19.2/administration/upgrade.html)
- [Odoo Upgrade Portal](https://upgrade.odoo.com/)
- [Odoo Support (upgrade issues)](https://www.odoo.com/help?stage=migration)
- [Upgrade a Customized Database](https://www.odoo.com/documentation/saas-19.2/developer/howtos/upgrade_custom_db.html)
- [Bugfix Updates (minor patches)](https://www.odoo.com/documentation/19.0/administration/on_premise/update.html)
