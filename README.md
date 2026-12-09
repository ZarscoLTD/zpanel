# ZARS Panel Community

The free Community edition of ZARS Panel: a clean, modern control panel for **one server** with the basic needs - websites with PHP
and free SSL, the file manager, databases, scheduled jobs, backups, the firewall and SSH, server status and two-step sign-in. Plain
PHP back end and a React web app. Free to use: no licence key and no fee (see LICENSE for the short terms).

Community edition 2.3.1 by Zars Company (ZARSCO). It is not updated on a fixed schedule; improvements (pull requests) are welcome.

## What you get

| Area | In the Community edition |
|---|---|
| Server status | CPU, memory, disk, load, network, services (start / stop / restart) |
| Websites | PHP sites (per-site PHP version) and static sites, domains and aliases, redirects |
| SSL | Free Let's Encrypt certificates, force HTTPS, automatic renewal |
| Files | File manager kept inside the site folder: edit, upload, zip / unzip, permissions |
| Databases | MariaDB / MySQL and PostgreSQL: create, users, import, backup |
| Scheduled jobs | Shell commands, URL calls, site and database backups on a schedule |
| Backups | Sites and databases, kept on the server, with retention and restore |
| Firewall and SSH | Port rules, block an IP address, SSH port and root-login switch |
| Your account | Strong password, two-step sign-in (authenticator app), API tokens |

## The full ZARS Panel adds

Email (Postfix + Dovecot, DKIM / SPF / DMARC), DNS zones and DNS cluster, FTP, the app store (WordPress, Laravel, server software),
resellers and hosting plans with their own brand, selling hosting with WHMCS / Blesta, moving from cPanel / Webuzo / any server,
cloud backups (S3, Google Drive, Dropbox ...), the virus scanner and Imunify, Docker, the web terminal, uptime monitor, staging,
WordPress and Laravel toolkits, signed one-click updates and help from our team - a paid licence per server:
https://panel.zarsx.in - prices: https://panel.zarsx.in/pricing - compare the editions: https://panel.zarsx.in/#compare

## Requirements

A fresh **Ubuntu 22.04 / 24.04** or **Debian 12** server (VPS or dedicated) with root access, at least 1 CPU and 1 GB of memory, a
public IP address, and ports 22, 80, 443 and the panel port open. Use a clean server: the installer sets up nginx, PHP, MariaDB and
the firewall.

## Install

    git clone https://github.com/ZarscoLTD/zpanel.git && cd zpanel
    sudo bash install/install.sh            # optional: --port 9443  --no-firewall

It prints the panel address, the user `admin` and a one-time password.

## First steps

1. Open the address, sign in, **change the password** and switch on **two-step sign-in** (My account).
2. Add your first website (Websites > Add), point the domain's A record to the server, then issue the free SSL certificate.
3. Create the database for your site (Databases) and upload the files (Files or SFTP).
4. Set a backup schedule (Scheduled jobs > Backup) and check the firewall rules.

## Update

This edition does not take the signed ZARSCO update packages. Update it from this repository:

    cd zpanel && git pull && sudo bash install/install.sh     # same options as the first time; your sites and data stay

## Uninstall

    sudo bash install/uninstall.sh

The panel is removed; your websites, databases and their files are left on the server.

## Security

- Every system command goes through `src/Exec.php` as an argument list (never a shell string).
- File paths are kept inside the site folder (`..`, symlinks out and unsafe zip entries are refused).
- nginx and SSH configuration is tested before it is applied and rolled back when refused; the firewall refuses rules that would
  lock out the panel or SSH.
- Secrets (database passwords, API tokens) are never stored in plain text or written to logs.

Found a security problem? Please write to us privately (https://insights.zarsx.in/contact) instead of opening a public issue.

## Develop and contribute

- `src/` back end, `public/index.php` front controller, `web/` React source (`cd web && npm ci && npm run build` writes `public/app`).
- Check your change: `php tools/community-smoke.php .` (dry run, touches nothing on the machine).
- Keep every system command in `src/Exec.php`; small, focused pull requests with a short description are easiest to review.

## People also search for

Free hosting control panel, free cPanel alternative, Webuzo alternative, Plesk alternative, DirectAdmin alternative, CyberPanel
alternative, HestiaCP alternative, aaPanel alternative, VPS control panel, web hosting panel for Ubuntu and Debian, free SSL with
Let's Encrypt, PHP website hosting panel, server management panel, website and database manager, backup and firewall panel.

All Zarsx products: https://insights.zarsx.in/products
