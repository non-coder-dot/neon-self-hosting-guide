# Self-Hosted Neon Core with Nginx, HTTPS, and Your Own Domain

**Beginner-friendly Ubuntu 24.04 guide**  
**Last reviewed:** July 22, 2026

---

## 1. Read This First

This guide installs the **open-source Neon database engine** from source on your own Ubuntu server.

It includes:

- Neon pageserver, safekeeper, storage broker, and PostgreSQL compute
- A dedicated Linux service account
- A PostgreSQL database and application user
- Automatic startup with systemd
- Your own domain connected through DNS
- Nginx web server configuration
- Free HTTPS certificates with Certbot
- A static service-status page
- An optional Nginx reverse-proxy configuration for a future HTTP API
- Secure PostgreSQL access through an SSH tunnel
- Database branching
- Logical backups and restore instructions
- Basic troubleshooting and security checks

> [!WARNING]
> Neon's official repository describes this installation method as a **local development environment for small experiments and testing code changes**. It is not a supported replacement for the complete managed Neon cloud platform.
>
> It does **not** automatically include the managed Neon Console, organizations, billing, autoscaling control plane, authentication service, Data API, object storage, serverless functions, or production support.
>
> Use this guide for development, internal systems, learning, and controlled experiments. Do not treat it as a highly available production BaaS without designing additional redundancy, monitoring, storage durability, authentication, disaster recovery, and security controls.

---

## 2. Final Architecture

The finished setup will look like this:

```text
Internet
   |
   +-- https://neon.example.com
   |        |
   |        +-- Nginx
   |             |
   |             +-- Static status page
   |             |
   |             +-- Optional HTTP API on 127.0.0.1:3000
   |
   +-- SSH: server.example.com:22
            |
            +-- SSH tunnel
                    |
                    +-- Neon PostgreSQL on 127.0.0.1:55432

Neon internal services:
- Storage broker: 127.0.0.1:50051
- Safekeeper:     127.0.0.1:5454
- Pageserver:     127.0.0.1:64000
- PostgreSQL:     127.0.0.1:55432
```

Only these ports should normally be public:

```text
22   SSH
80   HTTP
443  HTTPS
```

Do **not** publicly open Neon ports such as `55432`, `5454`, `50051`, or `64000`.

---

## 3. Requirements

### Recommended server

These are practical recommendations rather than official Neon production sizing guarantees:

| Resource | Recommended |
|---|---:|
| Operating system | Ubuntu Server 24.04 LTS |
| CPU | 8 vCPU |
| RAM | 16 GB |
| SSD storage | 80 GB or more |
| Swap | 8 GB if RAM is limited |
| Architecture | x86_64 |
| Access | A sudo-enabled SSH user |
| Network | Static public IPv4 address |

A smaller server may work, but compiling Neon can use substantial CPU, RAM, and disk space.

### You also need

- A registered domain
- Access to the domain's DNS panel
- The public IP address of your server
- An email address for Let's Encrypt certificate notices

---

## 4. Values Used in This Guide

This guide uses the following examples:

```text
Main service domain: neon.example.com
SSH hostname:        server.example.com
Optional API domain: api.example.com
Server IP:           203.0.113.10
Linux SSH user:      ubuntu
Admin email:         admin@example.com
```

Replace them with your real values.

Connect to your server:

```bash
ssh ubuntu@203.0.113.10
```

Create a small configuration file so you do not repeatedly type your domains:

```bash
sudo tee /etc/neon-install.env >/dev/null <<'EOF'
APP_DOMAIN="neon.example.com"
SSH_DOMAIN="server.example.com"
API_DOMAIN="api.example.com"
ADMIN_EMAIL="admin@example.com"
EOF
```

Load it:

```bash
source /etc/neon-install.env
```

Verify it:

```bash
printf 'Service domain: %s\nSSH domain: %s\nAPI domain: %s\nEmail: %s\n' \
  "$APP_DOMAIN" \
  "$SSH_DOMAIN" \
  "$API_DOMAIN" \
  "$ADMIN_EMAIL"
```

> Run `source /etc/neon-install.env` again after opening a new SSH session.

---

# Part A: Domain and DNS

## 5. Find the Server's Public IP

Run:

```bash
curl -4 https://icanhazip.com
```

You can also check the IP in your VPS provider's dashboard.

Record the address. It should remain static.

---

## 6. Create DNS Records

Open the DNS management panel for your domain.

Create these records:

| Type | Name | Value | Proxy |
|---|---|---|---|
| A | `neon` | Your server IPv4 | DNS only initially |
| A | `server` | Your server IPv4 | DNS only |
| A | `api` | Your server IPv4 | DNS only initially |

Example:

```text
A    neon     203.0.113.10
A    server   203.0.113.10
A    api      203.0.113.10
```

If your domain is `example.com`, these records create:

```text
neon.example.com
server.example.com
api.example.com
```

### Cloudflare users

Initially set the records to **DNS only**, shown as a gray cloud.

Keep `server.example.com` as DNS only because normal Cloudflare HTTP proxying does not proxy SSH.

Do not create an `AAAA` record unless your server has a correctly configured public IPv6 address.

---

## 7. Verify DNS

From your own computer, run:

```bash
nslookup neon.example.com
nslookup server.example.com
```

Alternatively:

```bash
dig +short neon.example.com
dig +short server.example.com
```

Both names should return your VPS IP.

You can also test SSH through the hostname:

```bash
ssh ubuntu@server.example.com
```

Do not continue to the HTTPS certificate step until the service domain resolves to the correct server.

---

# Part B: Prepare and Secure Ubuntu

## 8. Update the Server

Run:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt autoremove -y
```

Reboot if Ubuntu reports that a reboot is required:

```bash
if [ -f /var/run/reboot-required ]; then
  sudo reboot
fi
```

Reconnect after the reboot:

```bash
ssh ubuntu@server.example.com
```

Reload your variables:

```bash
source /etc/neon-install.env
```

---

## 9. Configure the Firewall

Install UFW:

```bash
sudo apt install -y ufw
```

Set safe defaults:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH before enabling the firewall:

```bash
sudo ufw allow 22/tcp
```

Allow web traffic:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable UFW:

```bash
sudo ufw --force enable
```

Check it:

```bash
sudo ufw status verbose
```

Expected public ports:

```text
22/tcp   ALLOW
80/tcp   ALLOW
443/tcp  ALLOW
```

Do not run:

```bash
# Do not do this:
sudo ufw allow 55432/tcp
```

---

## 10. Optional: Add Swap

Check existing swap:

```bash
swapon --show
```

If the command returns nothing and the server has limited RAM, create an 8 GB swap file:

```bash
sudo fallocate -l 8G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Make it persistent:

```bash
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Verify:

```bash
free -h
swapon --show
```

---

## 11. Install Basic Utilities

```bash
sudo apt install -y \
  ca-certificates \
  curl \
  git \
  jq \
  lsof \
  openssl \
  unzip
```

---

# Part C: Install and Build Neon

## 12. Install Neon Build Dependencies

Run the Ubuntu/Debian dependency set listed in the official Neon repository:

```bash
sudo apt install -y \
  build-essential \
  libtool \
  libreadline-dev \
  zlib1g-dev \
  flex \
  bison \
  libseccomp-dev \
  libssl-dev \
  clang \
  pkg-config \
  libpq-dev \
  cmake \
  postgresql-client \
  protobuf-compiler \
  libprotobuf-dev \
  libcurl4-openssl-dev \
  openssl \
  python3-poetry \
  lsof \
  libicu-dev
```

Check important programs:

```bash
git --version
clang --version
cmake --version
psql --version
protoc --version
```

Neon requires `protoc` version 3.15 or newer.

Check only the version number:

```bash
protoc --version
```

---

## 13. Create a Dedicated Neon User

Create the account:

```bash
sudo adduser --disabled-password --gecos "" neon
```

Create the installation directory:

```bash
sudo mkdir -p /srv/neon
sudo chown -R neon:neon /srv/neon
```

Check permissions:

```bash
ls -ld /srv/neon
```

Expected owner:

```text
neon neon
```

---

## 14. Install Rust as the Neon User

Switch to the `neon` account:

```bash
sudo -iu neon
```

Install Rustup:

```bash
curl --proto '=https' \
  --tlsv1.2 \
  -sSf https://sh.rustup.rs \
  | sh -s -- -y
```

Load Rust into the current shell:

```bash
source "$HOME/.cargo/env"
```

Check it:

```bash
rustc --version
cargo --version
rustup --version
```

The Neon repository contains a Rust toolchain file. Rustup uses it to select the project's expected toolchain.

---

## 15. Clone Neon

Still logged in as the `neon` user:

```bash
git clone --recursive \
  https://github.com/neondatabase/neon.git \
  /srv/neon/source
```

Enter the repository:

```bash
cd /srv/neon/source
```

Ensure submodules are complete:

```bash
git submodule update --init --recursive
```

Save the installed commit:

```bash
git rev-parse HEAD | tee /srv/neon/installed-commit.txt
```

Display it:

```bash
cat /srv/neon/installed-commit.txt
```

> Do not move the source directory to a path containing spaces.

---

## 16. Build Neon

For a release build:

```bash
cd /srv/neon/source
BUILD_TYPE=release make -j"$(nproc)" -s
```

If the build is terminated because the server runs out of memory, retry with fewer parallel jobs:

```bash
BUILD_TYPE=release make -j2 -s
```

For verbose output, remove `-s`:

```bash
BUILD_TYPE=release make -j2
```

Check that release binaries exist:

```bash
find target/release -maxdepth 1 -type f -executable | head -30
```

Also check the patched PostgreSQL installation:

```bash
ls -lah pg_install
```

---

# Part D: Initialize Neon

## 17. Initialize the Neon Data Directory

Make sure you are the `neon` user:

```bash
whoami
```

Expected:

```text
neon
```

Enter the repository:

```bash
cd /srv/neon/source
```

Initialize Neon:

```bash
cargo neon init
```

This creates:

```text
/srv/neon/source/.neon
```

Do not delete `.neon`; it contains the local Neon state and database data.

---

## 18. Start Neon Core Services

Run:

```bash
cargo neon start
```

This normally starts:

- Storage broker
- Pageserver
- Safekeeper

Check relevant processes:

```bash
ps aux | grep -E 'storage_broker|pageserver|safekeeper' | grep -v grep
```

Check listening ports:

```bash
ss -lntp | grep -E '50051|5454|64000'
```

They should be bound to `127.0.0.1`, not `0.0.0.0`.

---

## 19. Create the First Tenant

```bash
cargo neon tenant create --set-default
```

List tenants:

```bash
cargo neon tenant list
```

---

## 20. Create and Start the Main Compute Endpoint

Create the endpoint:

```bash
cargo neon endpoint create main
```

Start it:

```bash
cargo neon endpoint start main
```

List endpoints:

```bash
cargo neon endpoint list
```

A typical result is:

```text
ENDPOINT  ADDRESS          BRANCH NAME  STATUS
main      127.0.0.1:55432  main         running
```

Your actual output is the source of truth. The default example port is `55432`.

---

## 21. Test PostgreSQL

Connect:

```bash
psql \
  -h 127.0.0.1 \
  -p 55432 \
  -U cloud_admin \
  -d postgres
```

At the PostgreSQL prompt, run:

```sql
SELECT version();
SELECT current_database(), current_user;
```

Exit:

```sql
\q
```

You can also run a one-line test:

```bash
psql \
  -h 127.0.0.1 \
  -p 55432 \
  -U cloud_admin \
  -d postgres \
  -c "SELECT now(), current_database(), current_user;"
```

---

# Part E: Create the Application Database

## 22. Generate a Strong Password

Still as the `neon` user:

```bash
umask 077
APP_DB_PASSWORD="$(openssl rand -base64 36 | tr -d '\n')"
```

Check that it exists without printing the secret:

```bash
printf 'Password length: %s\n' "${#APP_DB_PASSWORD}"
```

---

## 23. Create the Role and Database

Run:

```bash
psql \
  -h 127.0.0.1 \
  -p 55432 \
  -U cloud_admin \
  -d postgres \
  -v app_password="$APP_DB_PASSWORD" <<'SQL'
CREATE ROLE app_user
  LOGIN
  PASSWORD :'app_password';

CREATE DATABASE app_db
  OWNER app_user;
SQL
```

If you accidentally run this command twice, PostgreSQL will report that the role or database already exists. That is expected.

---

## 24. Save the Database Connection Details

Create a protected environment file:

```bash
cat > /home/neon/app-db.env <<EOF
APP_DB_HOST=127.0.0.1
APP_DB_PORT=55432
APP_DB_NAME=app_db
APP_DB_USER=app_user
APP_DB_PASSWORD='${APP_DB_PASSWORD}'
EOF
```

Protect it:

```bash
chmod 600 /home/neon/app-db.env
```

Check the permissions:

```bash
ls -l /home/neon/app-db.env
```

Expected:

```text
-rw------- 1 neon neon ...
```

Store the password in a password manager.

---

## 25. Test the Application User

Load the environment:

```bash
set -a
source /home/neon/app-db.env
set +a
```

Connect:

```bash
PGPASSWORD="$APP_DB_PASSWORD" psql \
  -h "$APP_DB_HOST" \
  -p "$APP_DB_PORT" \
  -U "$APP_DB_USER" \
  -d "$APP_DB_NAME"
```

Create a test table:

```sql
CREATE TABLE todos (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    completed BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

INSERT INTO todos (title)
VALUES ('My self-hosted Neon database is working');

SELECT * FROM todos;
```

Exit:

```sql
\q
```

---

# Part F: Run Neon with systemd

## 26. Stop the Manually Started Cluster

Run as the `neon` user:

```bash
cd /srv/neon/source
cargo neon stop
```

Exit the `neon` shell:

```bash
exit
```

You should now be back to your normal sudo-enabled user.

Check:

```bash
whoami
```

---

## 27. Create the systemd Unit

Create the service:

```bash
sudo tee /etc/systemd/system/neon-core.service >/dev/null <<'EOF'
[Unit]
Description=Experimental self-hosted Neon core
Documentation=https://github.com/neondatabase/neon
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
User=neon
Group=neon
WorkingDirectory=/srv/neon/source

Environment=HOME=/home/neon
Environment=PATH=/home/neon/.cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

ExecStart=/bin/bash -lc 'cargo neon start && cargo neon endpoint start main'
ExecStop=/bin/bash -lc 'cargo neon stop'

RemainAfterExit=yes
TimeoutStartSec=0
TimeoutStopSec=180

[Install]
WantedBy=multi-user.target
EOF
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable and start Neon:

```bash
sudo systemctl enable --now neon-core.service
```

Check status:

```bash
sudo systemctl status neon-core.service --no-pager
```

Check endpoints:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  cargo neon endpoint list
'
```

Test PostgreSQL:

```bash
sudo -iu neon bash -lc '
  source /home/neon/app-db.env
  PGPASSWORD="$APP_DB_PASSWORD" psql \
    -h "$APP_DB_HOST" \
    -p "$APP_DB_PORT" \
    -U "$APP_DB_USER" \
    -d "$APP_DB_NAME" \
    -c "SELECT now();"
'
```

### Common service commands

Restart:

```bash
sudo systemctl restart neon-core.service
```

Stop:

```bash
sudo systemctl stop neon-core.service
```

Start:

```bash
sudo systemctl start neon-core.service
```

Logs:

```bash
sudo journalctl \
  -u neon-core.service \
  -n 200 \
  --no-pager
```

Follow logs:

```bash
sudo journalctl -fu neon-core.service
```

---

# Part G: Install Nginx and Host the Domain

## 28. Install Nginx

```bash
sudo apt update
sudo apt install -y nginx
```

Enable it:

```bash
sudo systemctl enable --now nginx
```

Check status:

```bash
sudo systemctl status nginx --no-pager
```

Test the default page using the server IP:

```bash
curl -I http://127.0.0.1
```

Expected status:

```text
HTTP/1.1 200 OK
```

---

## 29. Create the Domain Status Page

Reload your domain variables:

```bash
source /etc/neon-install.env
```

Create the website directory:

```bash
sudo mkdir -p /var/www/neon-status
```

Create the page:

```bash
sudo tee /var/www/neon-status/index.html >/dev/null <<EOF
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Private Neon Service</title>
  <style>
    :root {
      color-scheme: light dark;
      font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
    }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #0b1020;
      color: #edf3ff;
    }
    main {
      width: min(720px, calc(100% - 48px));
      padding: 40px;
      border: 1px solid #26314f;
      border-radius: 20px;
      background: #121a2f;
      box-shadow: 0 20px 70px rgba(0, 0, 0, .35);
    }
    h1 {
      margin-top: 0;
      font-size: clamp(2rem, 5vw, 3.4rem);
    }
    .status {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 10px 14px;
      border-radius: 999px;
      background: #153c2a;
      color: #8af0b6;
      font-weight: 700;
    }
    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: currentColor;
    }
    code {
      color: #a9c9ff;
    }
  </style>
</head>
<body>
  <main>
    <div class="status"><span class="dot"></span>Nginx is online</div>
    <h1>Private Neon Service</h1>
    <p>This domain is hosted on your own Ubuntu server.</p>
    <p>The PostgreSQL endpoint remains private on <code>127.0.0.1:55432</code>.</p>
    <p>Domain: <code>${APP_DOMAIN}</code></p>
  </main>
</body>
</html>
EOF
```

Set ownership and permissions:

```bash
sudo chown -R www-data:www-data /var/www/neon-status
sudo find /var/www/neon-status -type d -exec chmod 755 {} \;
sudo find /var/www/neon-status -type f -exec chmod 644 {} \;
```

---

## 30. Create the Nginx Server Block

Create the configuration:

```bash
sudo tee /etc/nginx/sites-available/neon-status >/dev/null <<EOF
server {
    listen 80;
    listen [::]:80;

    server_name ${APP_DOMAIN};

    root /var/www/neon-status;
    index index.html;

    access_log /var/log/nginx/neon-status.access.log;
    error_log  /var/log/nginx/neon-status.error.log;

    location / {
        try_files \$uri \$uri/ =404;
    }

    location = /health {
        default_type application/json;
        return 200 '{"status":"online","service":"nginx"}';
    }

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
}
EOF
```

Enable it:

```bash
sudo ln -sfn \
  /etc/nginx/sites-available/neon-status \
  /etc/nginx/sites-enabled/neon-status
```

Disable the default site:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Test the Nginx configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Test locally while sending the domain in the Host header:

```bash
curl -I \
  -H "Host: $APP_DOMAIN" \
  http://127.0.0.1
```

Test the health route:

```bash
curl \
  -H "Host: $APP_DOMAIN" \
  http://127.0.0.1/health
```

Test through public DNS:

```bash
curl -I "http://$APP_DOMAIN"
curl "http://$APP_DOMAIN/health"
```

---

# Part H: Enable HTTPS with Certbot

## 31. Install Certbot Using Snap

Install Snap support:

```bash
sudo apt install -y snapd
```

Remove conflicting Certbot packages if present:

```bash
sudo apt remove -y certbot python3-certbot-nginx || true
```

Install Certbot:

```bash
sudo snap install --classic certbot
```

Create the command link:

```bash
sudo ln -sf /snap/bin/certbot /usr/local/bin/certbot
```

Check it:

```bash
certbot --version
```

---

## 32. Request the HTTPS Certificate

Reload your variables:

```bash
source /etc/neon-install.env
```

Run:

```bash
sudo certbot \
  --nginx \
  -d "$APP_DOMAIN" \
  -m "$ADMIN_EMAIL" \
  --agree-tos \
  --no-eff-email \
  --redirect
```

Certbot should:

- Validate that the domain points to the server
- Obtain a Let's Encrypt certificate
- Modify the Nginx server block
- Redirect HTTP to HTTPS

Test:

```bash
curl -I "https://$APP_DOMAIN"
curl "https://$APP_DOMAIN/health"
```

Open in your browser:

```text
https://neon.example.com
```

---

## 33. Test Certificate Renewal

Run:

```bash
sudo certbot renew --dry-run
```

Check the renewal timer:

```bash
systemctl list-timers | grep -i certbot || true
```

List certificates:

```bash
sudo certbot certificates
```

---

# Part I: Optional Nginx Reverse Proxy for an HTTP API

## 34. Important Distinction

Nginx's normal `http` configuration proxies HTTP, HTTPS, WebSocket, gRPC, and similar application traffic.

PostgreSQL does not use HTTP.

Do not point this at the Neon PostgreSQL port:

```nginx
# Wrong and unsafe:
proxy_pass http://127.0.0.1:55432;
```

A future backend API can connect privately to PostgreSQL and listen locally on a port such as:

```text
127.0.0.1:3000
```

Nginx can then publish the backend as:

```text
https://api.example.com
```

---

## 35. Create a WebSocket Connection Map

This supports HTTP APIs that also use WebSockets:

```bash
sudo tee /etc/nginx/conf.d/websocket-map.conf >/dev/null <<'EOF'
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
EOF
```

---

## 36. Create the Optional API Server Block

Only complete this section after an API is actually running on `127.0.0.1:3000`.

Reload variables:

```bash
source /etc/neon-install.env
```

Create the configuration:

```bash
sudo tee /etc/nginx/sites-available/neon-api >/dev/null <<EOF
server {
    listen 80;
    listen [::]:80;

    server_name ${API_DOMAIN};

    access_log /var/log/nginx/neon-api.access.log;
    error_log  /var/log/nginx/neon-api.error.log;

    client_max_body_size 20m;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto \$scheme;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection \$connection_upgrade;

        proxy_connect_timeout 10s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "no-referrer" always;
}
EOF
```

Enable it:

```bash
sudo ln -sfn \
  /etc/nginx/sites-available/neon-api \
  /etc/nginx/sites-enabled/neon-api
```

Test:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

Request HTTPS after the API is online and DNS resolves:

```bash
sudo certbot \
  --nginx \
  -d "$API_DOMAIN" \
  -m "$ADMIN_EMAIL" \
  --agree-tos \
  --no-eff-email \
  --redirect
```

If no backend is listening on port `3000`, Nginx will return:

```text
502 Bad Gateway
```

Check the port:

```bash
sudo ss -lntp | grep ':3000'
```

---

# Part J: Secure Database Access from Your Computer

## 37. Use an SSH Tunnel

Keep PostgreSQL private on:

```text
127.0.0.1:55432
```

On your own computer, open a terminal and run:

```bash
ssh -N \
  -L 55432:127.0.0.1:55432 \
  ubuntu@server.example.com
```

Keep that terminal window open.

Your local machine now forwards:

```text
localhost:55432
```

to:

```text
server 127.0.0.1:55432
```

---

## 38. Connect with psql from Your Computer

Install a PostgreSQL client on your computer, then run:

```bash
PGPASSWORD='YOUR_APP_PASSWORD' psql \
  -h 127.0.0.1 \
  -p 55432 \
  -U app_user \
  -d app_db
```

The password is stored on the server at:

```text
/home/neon/app-db.env
```

Do not copy that file into a public repository.

---

## 39. DBeaver, TablePlus, or pgAdmin Settings

### PostgreSQL settings

```text
Host:     127.0.0.1
Port:     55432
Database: app_db
Username: app_user
Password: your application database password
```

### Built-in SSH tunnel settings

```text
SSH host: server.example.com
SSH port: 22
SSH user: ubuntu
```

Prefer SSH key authentication instead of an SSH password.

---

# Part K: Neon Branching

## 40. Create a Staging Branch

Switch to the Neon user:

```bash
sudo -iu neon
cd /srv/neon/source
```

Create the branch:

```bash
cargo neon timeline branch \
  --branch-name staging
```

List timelines:

```bash
cargo neon timeline list
```

Create a compute endpoint for the branch:

```bash
cargo neon endpoint create staging \
  --branch-name staging
```

Start it:

```bash
cargo neon endpoint start staging
```

List endpoints:

```bash
cargo neon endpoint list
```

A typical staging port may be `55434`, but use the port shown by your installation.

Test:

```bash
source /home/neon/app-db.env

PGPASSWORD="$APP_DB_PASSWORD" psql \
  -h 127.0.0.1 \
  -p 55434 \
  -U "$APP_DB_USER" \
  -d "$APP_DB_NAME" \
  -c "SELECT * FROM todos;"
```

Changes made to the staging branch do not change the main branch.

Exit:

```bash
exit
```

> The current systemd unit automatically starts only the `main` endpoint. Add additional endpoint start commands to the unit only after testing them.

---

# Part L: Backups

## 41. Create a Manual Logical Backup

Create the directory:

```bash
sudo install \
  -d \
  -o neon \
  -g neon \
  -m 700 \
  /var/backups/neon
```

Run the backup:

```bash
sudo -iu neon bash -lc '
  source /home/neon/app-db.env

  PGPASSWORD="$APP_DB_PASSWORD" pg_dump \
    -h "$APP_DB_HOST" \
    -p "$APP_DB_PORT" \
    -U "$APP_DB_USER" \
    -d "$APP_DB_NAME" \
    --format=custom \
    --file="/var/backups/neon/app_db_$(date +%F_%H-%M-%S).dump"
'
```

List backups:

```bash
sudo ls -lh /var/backups/neon
```

Inspect a backup:

```bash
sudo -iu neon pg_restore \
  --list \
  /var/backups/neon/app_db_DATE_TIME.dump \
  | head -30
```

Replace `app_db_DATE_TIME.dump` with the real filename.

---

## 42. Restore a Backup

Create an empty restore database:

```bash
sudo -iu neon psql \
  -h 127.0.0.1 \
  -p 55432 \
  -U cloud_admin \
  -d postgres \
  -c "CREATE DATABASE app_db_restored OWNER app_user;"
```

Restore:

```bash
sudo -iu neon bash -lc '
  source /home/neon/app-db.env

  PGPASSWORD="$APP_DB_PASSWORD" pg_restore \
    -h "$APP_DB_HOST" \
    -p "$APP_DB_PORT" \
    -U "$APP_DB_USER" \
    -d app_db_restored \
    --no-owner \
    /var/backups/neon/app_db_DATE_TIME.dump
'
```

Test:

```bash
sudo -iu neon bash -lc '
  source /home/neon/app-db.env

  PGPASSWORD="$APP_DB_PASSWORD" psql \
    -h "$APP_DB_HOST" \
    -p "$APP_DB_PORT" \
    -U "$APP_DB_USER" \
    -d app_db_restored \
    -c "SELECT * FROM todos;"
'
```

---

## 43. Optional Daily Backup Timer

Create a backup service:

```bash
sudo tee /etc/systemd/system/neon-app-backup.service >/dev/null <<'EOF'
[Unit]
Description=Logical backup of the Neon application database
After=neon-core.service
Requires=neon-core.service

[Service]
Type=oneshot
User=neon
Group=neon
EnvironmentFile=/home/neon/app-db.env

ExecStart=/bin/bash -lc 'mkdir -p /var/backups/neon && PGPASSWORD="$APP_DB_PASSWORD" pg_dump -h "$APP_DB_HOST" -p "$APP_DB_PORT" -U "$APP_DB_USER" -d "$APP_DB_NAME" --format=custom --file="/var/backups/neon/app_db_$(date +%%F_%%H-%%M-%%S).dump"'
ExecStartPost=/bin/bash -lc 'find /var/backups/neon -type f -name "app_db_*.dump" -mtime +14 -delete'
EOF
```

Create the timer:

```bash
sudo tee /etc/systemd/system/neon-app-backup.timer >/dev/null <<'EOF'
[Unit]
Description=Run the Neon application backup daily

[Timer]
OnCalendar=*-*-* 03:15:00
Persistent=true
RandomizedDelaySec=10m

[Install]
WantedBy=timers.target
EOF
```

Reload and enable:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now neon-app-backup.timer
```

Check:

```bash
systemctl list-timers | grep neon-app-backup
```

Test immediately:

```bash
sudo systemctl start neon-app-backup.service
```

Check status:

```bash
sudo systemctl status neon-app-backup.service --no-pager
sudo ls -lh /var/backups/neon
```

> Copy backups to another server or object-storage provider. Backups kept only on the same VPS do not protect you from complete server or disk failure.

---

# Part M: Monitoring and Verification

## 44. Check Every Component

### Neon service

```bash
sudo systemctl status neon-core.service --no-pager
```

### Neon endpoints

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  cargo neon endpoint list
'
```

### PostgreSQL query

```bash
sudo -iu neon bash -lc '
  source /home/neon/app-db.env
  PGPASSWORD="$APP_DB_PASSWORD" psql \
    -h "$APP_DB_HOST" \
    -p "$APP_DB_PORT" \
    -U "$APP_DB_USER" \
    -d "$APP_DB_NAME" \
    -c "SELECT now();"
'
```

### Nginx

```bash
sudo nginx -t
sudo systemctl status nginx --no-pager
```

### HTTPS

```bash
source /etc/neon-install.env
curl -I "https://$APP_DOMAIN"
curl "https://$APP_DOMAIN/health"
```

### Firewall

```bash
sudo ufw status verbose
```

### Listening ports

```bash
sudo ss -lntp
```

Confirm:

- `80` and `443` can listen publicly
- `22` is public for SSH
- `55432`, `5454`, `50051`, and `64000` are bound only to `127.0.0.1`

A problematic output would contain:

```text
0.0.0.0:55432
```

A safer output is:

```text
127.0.0.1:55432
```

---

## 45. Reboot Test

Reboot:

```bash
sudo reboot
```

Reconnect:

```bash
ssh ubuntu@server.example.com
```

Check Neon:

```bash
sudo systemctl status neon-core.service --no-pager
```

Check Nginx:

```bash
sudo systemctl status nginx --no-pager
```

Check HTTPS:

```bash
source /etc/neon-install.env
curl "https://$APP_DOMAIN/health"
```

Check PostgreSQL:

```bash
sudo -iu neon bash -lc '
  source /home/neon/app-db.env
  PGPASSWORD="$APP_DB_PASSWORD" psql \
    -h "$APP_DB_HOST" \
    -p "$APP_DB_PORT" \
    -U "$APP_DB_USER" \
    -d "$APP_DB_NAME" \
    -c "SELECT now();"
'
```

---

# Part N: Updating Neon

## 46. Safe Update Procedure

Because this is an experimental source installation, do not update blindly.

Create a backup first:

```bash
sudo systemctl start neon-app-backup.service
sudo ls -lh /var/backups/neon
```

Record the current commit:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  git rev-parse HEAD
'
```

Stop Neon:

```bash
sudo systemctl stop neon-core.service
```

Fetch changes:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  git fetch --all --tags
'
```

Check out a specific commit that you have decided to test:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  git checkout TESTED_COMMIT_HASH
  git submodule update --init --recursive
'
```

Rebuild:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  source /home/neon/.cargo/env
  BUILD_TYPE=release make -j2 -s
'
```

Start:

```bash
sudo systemctl start neon-core.service
```

Verify:

```bash
sudo systemctl status neon-core.service --no-pager
```

If the update fails, return to the previous saved commit and rebuild.

---

# Part O: Troubleshooting

## 47. Nginx Configuration Error

Test:

```bash
sudo nginx -t
```

View errors:

```bash
sudo journalctl -u nginx -n 100 --no-pager
sudo tail -100 /var/log/nginx/error.log
```

After correcting the file:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## 48. Domain Does Not Open

Check DNS:

```bash
source /etc/neon-install.env
dig +short "$APP_DOMAIN"
```

Check the server's public IP:

```bash
curl -4 https://icanhazip.com
```

Check firewall:

```bash
sudo ufw status
```

Check Nginx:

```bash
sudo systemctl status nginx --no-pager
```

Test locally:

```bash
curl -I \
  -H "Host: $APP_DOMAIN" \
  http://127.0.0.1
```

---

## 49. Certbot Validation Fails

Verify:

1. The domain resolves to this server.
2. Port `80` is open.
3. Nginx is running.
4. A Cloudflare proxy is temporarily disabled if it is interfering.
5. No incorrect `AAAA` record points somewhere else.

Commands:

```bash
source /etc/neon-install.env
dig +short A "$APP_DOMAIN"
dig +short AAAA "$APP_DOMAIN"
sudo ufw status
sudo nginx -t
sudo systemctl status nginx --no-pager
```

Retry:

```bash
sudo certbot \
  --nginx \
  -d "$APP_DOMAIN" \
  -m "$ADMIN_EMAIL" \
  --agree-tos \
  --no-eff-email \
  --redirect
```

---

## 50. Neon Service Fails

Check logs:

```bash
sudo journalctl \
  -u neon-core.service \
  -n 300 \
  --no-pager
```

Run endpoint listing manually:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  cargo neon endpoint list
'
```

Check processes:

```bash
ps aux | grep -E \
  'storage_broker|pageserver|safekeeper|postgres' \
  | grep -v grep
```

Check ports:

```bash
sudo ss -lntp | grep -E \
  '50051|5454|64000|55432'
```

---

## 51. Port Already in Use

Check the port:

```bash
sudo lsof -i :55432
```

Or:

```bash
sudo ss -lntp | grep ':55432'
```

Stop the conflicting service before restarting Neon.

---

## 52. Build Is Killed

Check memory:

```bash
free -h
```

Check disk:

```bash
df -h
```

Check kernel messages:

```bash
sudo dmesg -T | tail -100
```

Retry using fewer jobs:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  source /home/neon/.cargo/env
  BUILD_TYPE=release make -j2
'
```

Add swap if the server has none.

---

## 53. Reset a Broken Experimental Cluster

> [!DANGER]
> This procedure creates a new empty Neon state. Do not do it unless you have a usable logical backup.

Stop Neon:

```bash
sudo systemctl stop neon-core.service
```

Move the old state instead of deleting it:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  mv .neon ".neon.failed.$(date +%F_%H-%M-%S)"
'
```

Initialize again:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  cargo neon init
  cargo neon start
  cargo neon tenant create --set-default
  cargo neon endpoint create main
  cargo neon endpoint start main
'
```

Stop the manually started cluster:

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  cargo neon stop
'
```

Start systemd:

```bash
sudo systemctl start neon-core.service
```

Recreate the application role and database, then restore the latest logical backup.

---

# Part P: Security Checklist

## 54. Required Checks

- [ ] SSH uses keys instead of passwords.
- [ ] Root SSH login is disabled.
- [ ] UFW allows only ports 22, 80, and 443.
- [ ] PostgreSQL listens only on `127.0.0.1`.
- [ ] Neon internal ports listen only on `127.0.0.1`.
- [ ] `/home/neon/app-db.env` is mode `600`.
- [ ] Application code does not use `cloud_admin`.
- [ ] HTTPS works.
- [ ] `certbot renew --dry-run` succeeds.
- [ ] Backups are copied off the VPS.
- [ ] Restore procedure has been tested.
- [ ] OS security updates are installed regularly.
- [ ] The installed Neon Git commit is recorded.
- [ ] Updates are tested before replacing the existing commit.
- [ ] A monitoring system checks disk space, memory, services, and backup age.

---

## 55. Optional SSH Hardening

Before changing SSH settings, make sure SSH key login already works in a second terminal.

Edit:

```bash
sudo nano /etc/ssh/sshd_config
```

Recommended settings:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Test the configuration:

```bash
sudo sshd -t
```

Reload SSH:

```bash
sudo systemctl reload ssh
```

Do not close your current session until you have confirmed a new SSH session works.

---

# Part Q: What This Setup Does Not Provide

This guide provides the Neon database core and a domain-facing Nginx layer.

A complete BaaS would still require separate components for:

| Feature | Possible self-hosted component |
|---|---|
| User authentication | Better Auth, Keycloak, or another auth server |
| REST database API | PostgREST or your own backend |
| Object storage | MinIO or another S3-compatible system |
| Realtime API | Custom service or dedicated realtime platform |
| Functions | Containerized application workers |
| Web console | Custom dashboard or PostgreSQL administration UI |
| API rate limiting | Nginx, Kong, Traefik, or application middleware |
| Metrics | Prometheus and Grafana |
| Central logs | Loki, OpenSearch, or another logging platform |
| HA and failover | Multiple servers plus an engineered control plane |
| Durable off-server backups | Remote object storage or another backup host |

Nginx can expose HTTP services such as a REST API, authentication server, and dashboard under separate subdomains.

---

# Part R: Quick Command Reference

## Neon

```bash
sudo systemctl status neon-core
sudo systemctl restart neon-core
sudo journalctl -fu neon-core
```

## Endpoints

```bash
sudo -iu neon bash -lc '
  cd /srv/neon/source
  cargo neon endpoint list
'
```

## PostgreSQL

```bash
sudo -iu neon bash -lc '
  source /home/neon/app-db.env
  PGPASSWORD="$APP_DB_PASSWORD" psql \
    -h "$APP_DB_HOST" \
    -p "$APP_DB_PORT" \
    -U "$APP_DB_USER" \
    -d "$APP_DB_NAME"
'
```

## Nginx

```bash
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl status nginx
```

## HTTPS

```bash
sudo certbot certificates
sudo certbot renew --dry-run
```

## Firewall

```bash
sudo ufw status verbose
```

## Ports

```bash
sudo ss -lntp
```

## Backup

```bash
sudo systemctl start neon-app-backup.service
sudo ls -lh /var/backups/neon
```

---

# Part S: Official References

The commands and limitations in this guide were checked against these primary sources:

1. Neon official repository and local development instructions  
   https://github.com/neondatabase/neon

2. Nginx official beginner's guide  
   https://nginx.org/en/docs/beginners_guide.html

3. Nginx official HTTP proxy module documentation  
   https://nginx.org/en/docs/http/ngx_http_proxy_module.html

4. Nginx official WebSocket proxy documentation  
   https://nginx.org/en/docs/http/websocket.html

5. Certbot official Nginx instructions  
   https://certbot.eff.org/instructions?ws=nginx&os=snap

6. PostgreSQL `pg_dump` documentation  
   https://www.postgresql.org/docs/current/app-pgdump.html

7. PostgreSQL `pg_restore` documentation  
   https://www.postgresql.org/docs/current/app-pgrestore.html

---

## Final Result

After completing the guide, you should have:

```text
https://neon.example.com
```

serving an HTTPS-protected status page through Nginx, while Neon PostgreSQL remains private at:

```text
127.0.0.1:55432
```

Remote database access should use:

```bash
ssh -N \
  -L 55432:127.0.0.1:55432 \
  ubuntu@server.example.com
```

This separation is intentional:

```text
Public:
- Nginx
- HTTPS website
- Future authenticated HTTP API

Private:
- PostgreSQL
- Neon pageserver
- Neon safekeeper
- Neon storage broker
```
