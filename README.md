# Installing the Latest PostgreSQL on Ubuntu 24.04 (with pgAdmin 4)

Ubuntu 24.04's default repos ship an older PostgreSQL (v16). To get the **latest major version (PostgreSQL 18)** with ongoing updates, install from the official PostgreSQL APT repository (PGDG) instead.

---

## Phase 1 — Add the Official PostgreSQL APT Repository

```bash
# Update existing packages
sudo apt update && sudo apt upgrade -y

# Install prerequisites
sudo apt install -y curl ca-certificates gnupg

# Create the keyring directory and import the PostgreSQL signing key
sudo install -d /usr/share/postgresql-common/pgdg
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc \
  --fail https://www.postgresql.org/media/keys/ACCC4CF8.asc

# Add the repository (auto-detects your Ubuntu codename, e.g. "noble")
. /etc/os-release
sudo sh -c "echo 'deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt ${VERSION_CODENAME}-pgdg main' > /etc/apt/sources.list.d/pgdg.list"

# Refresh package index
sudo apt update
```

> 💡 Instead of the manual steps above, PostgreSQL also ships a helper script that does the same thing automatically:
> ```bash
> sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
> ```

---

## Phase 2 — Install PostgreSQL

```bash
# Install the latest available major version (currently PostgreSQL 18)
sudo apt install -y postgresql postgresql-contrib

# Or pin a specific major version explicitly
sudo apt install -y postgresql-18
```

Verify the service is active:

```bash
sudo systemctl status postgresql
sudo systemctl enable postgresql   # start on boot
```

Check the installed version:

```bash
psql --version
sudo -u postgres psql -c "SELECT version();"
```

---

## Phase 3 — Set a Password for the `postgres` Superuser

By default, PostgreSQL uses **peer authentication**, so you log in via the Linux `postgres` system user first.

```bash
sudo -u postgres psql
```

Inside the `psql` prompt:

```sql
ALTER USER postgres WITH PASSWORD 'your_strong_password';
\q
```

(Optional) Create a dedicated application role instead of using `postgres` for daily work:

```bash
sudo -u postgres createuser --interactive --pwprompt myappuser
sudo -u postgres createdb myappdb -O myappuser
```

---

## Phase 4 — Install pgAdmin 4 (GUI Client)

```bash
# Install curl if not already present
sudo apt install -y curl

# Import the pgAdmin signing key
curl -fsSL https://www.pgadmin.org/static/packages_pgadmin_org.pub | \
  sudo gpg --dearmor -o /usr/share/keyrings/packages-pgadmin-org.gpg

# Add the pgAdmin repository
sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/packages-pgadmin-org.gpg] https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list'

# Update and install
sudo apt update

# Desktop GUI app
sudo apt install -y pgadmin4-desktop

# OR web-based version (accessible via browser at localhost)
# sudo apt install -y pgadmin4-web
# sudo /usr/pgadmin4/bin/setup-web.sh
```

Launch it from the **Ubuntu Applications menu** (search "pgAdmin 4"), or run:

```bash
pgadmin4
```

---

## Phase 5 — Connect pgAdmin to Your Database

1. Open pgAdmin 4 → set a master password if prompted.
2. Right-click **Servers** → **Register** → **Server…**
3. **General tab:** Name → e.g. `Local PostgreSQL`
4. **Connection tab:**

| Field | Value |
|---|---|
| Host name/address | `localhost` |
| Port | `5432` |
| Maintenance database | `postgres` |
| Username | `postgres` |
| Password | *(the password from Phase 3)* |

5. Click **Save**.

---

## Phase 6 (Optional) — Allow Remote Connections

Edit the config files (path depends on version, e.g. `/etc/postgresql/18/main/`):

```bash
sudo nano /etc/postgresql/18/main/postgresql.conf
```
Set:
```
listen_addresses = '*'
```

```bash
sudo nano /etc/postgresql/18/main/pg_hba.conf
```
Add:
```
host    all             all             0.0.0.0/0               scram-sha-256
```

Restart PostgreSQL and open the firewall port:

```bash
sudo systemctl restart postgresql
sudo ufw allow 5432/tcp
```

⚠️ Only open PostgreSQL to the public internet if you understand the security implications. Prefer restricting to a specific IP/subnet.

---

## Quick Reference — Service Management

```bash
sudo systemctl start postgresql      # start
sudo systemctl stop postgresql       # stop
sudo systemctl restart postgresql    # restart
sudo systemctl reload postgresql     # reload config without downtime
sudo systemctl status postgresql     # check status
```

## Quick Reference — Uninstall (Caution: Destroys Data)

```bash
sudo systemctl stop postgresql
sudo apt purge postgresql* -y
sudo apt autoremove -y
sudo rm -rf /var/lib/postgresql/ /etc/postgresql/ /var/log/postgresql/
sudo deluser postgres
```

---

## Notes

- Ubuntu 24.04's built-in repo defaults to PostgreSQL 16; the PGDG repository above gives you PostgreSQL 18 (latest stable as of mid-2026) with timely security updates.
- Each major PostgreSQL version can be installed side-by-side; they use separate data directories under `/etc/postgresql/<version>/` and `/var/lib/postgresql/<version>/`.
- Default port is `5432`; change it via the `port` setting in `postgresql.conf` if needed.
