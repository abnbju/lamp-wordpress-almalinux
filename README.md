# LAMP Stack + WordPress on AlmaLinux

## Overview
This project demonstrates a complete manual setup of a LAMP stack
(Linux, Apache, MariaDB, PHP) and WordPress on AlmaLinux.

The goal of this project is to understand how each component works
together without using control panels or automated installers.

---

## Environment
- OS: AlmaLinux
- Web Server: Apache (httpd)
- Database: MariaDB
- PHP
- CMS: WordPress
- Setup Type: Localhost (Development)

---

## Stack Installation Summary

### Apache
- Installed using dnf
- Enabled and started via systemctl
- Verified using browser and httpd status

### PHP
- Installed PHP and required extensions
- Verified using phpinfo()

### MariaDB
- Installed and secured
- Created WordPress database and user
- Verified database connectivity

### WordPress
- Downloaded manually from wordpress.org
- Configured wp-config.php
- Installed via browser
- Dashboard accessible via /wp-admin

---

## Database Setup (Example)
```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
