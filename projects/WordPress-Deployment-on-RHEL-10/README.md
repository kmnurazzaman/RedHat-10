# Enterprise WordPress Deployment on RHEL 10

**Author:** K M Nurazzaman  
**Platform:** Red Hat Enterprise Linux 10  
**Web Server:** Apache HTTP Server  
**Application Runtime:** PHP-FPM  
**Database:** MariaDB  
**Security:** SELinux and Linux File Permissions

## 1. Project Overview

This project demonstrates how to deploy a WordPress website on Red Hat Enterprise Linux 10 using an enterprise-oriented infrastructure configuration.

The implementation uses Apache HTTP Server, PHP-FPM, and MariaDB. It also incorporates Linux permission management and SELinux policies to protect application files and control web-server access.

### Architecture

| Component | Technology |
|---|---|
| Operating System | RHEL 10 |
| Web Server | Apache HTTP Server (httpd) |
| Application Runtime | PHP-FPM |
| Database | MariaDB |
| Application | WordPress |
| Security | SELinux |
| Service Management | systemd |
| Package Management | DNF |

### Deployment workflow

1. Update the RHEL system and install required packages.
2. Configure and secure MariaDB.
3. Create a WordPress database and database user.
4. Download and configure WordPress.
5. Configure the Apache virtual host.
6. Apply Linux permissions and SELinux policies.
7. Enable and start application services.
8. Validate the deployment.

## 2. Prerequisites

Before starting, ensure that you have:

- A working RHEL 10 installation.
- Root or sudo privileges.
- An active Red Hat subscription or access to the required repositories.
- Internet connectivity for package installation and WordPress download.
- A domain name or server IP address.
- Sufficient storage for WordPress files and database data.

## 3. Update the System and Install Required Packages

Update the system:

```bash
sudo dnf update -y
```

Install Apache, PHP-FPM, PHP extensions, MariaDB, and supporting utilities:

```bash
sudo dnf install -y \
httpd \
php \
php-fpm \
php-common \
php-curl \
php-gd \
php-intl \
php-mbstring \
php-mysqlnd \
php-soap \
php-xml \
php-pecl-zip \
mariadb-server \
wget \
tar
```

Check the installed versions:

```bash
httpd -v
php -v
mariadb --version
```

## 4. Configure the MariaDB Database Server

Enable and start MariaDB:

```bash
sudo systemctl enable --now mariadb
```

Verify the service:

```bash
sudo systemctl status mariadb
```

### Secure MariaDB

Run the security configuration utility:

```bash
sudo mariadb-secure-installation
```

Follow the prompts to apply appropriate security settings, including removing unnecessary default accounts and restricting remote administrative access.

### Create the WordPress database

Log in to MariaDB:

```bash
sudo mariadb
```

Create a dedicated database and user:

```sql
CREATE DATABASE wordpress_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

CREATE USER 'wordpress_user'@'localhost'
IDENTIFIED BY 'REPLACE_WITH_A_STRONG_PASSWORD';

GRANT ALL PRIVILEGES ON wordpress_db.*
TO 'wordpress_user'@'localhost';

FLUSH PRIVILEGES;

EXIT;
```

**Security note:** Use a strong, unique database password. Do not publish real credentials in your GitHub repository.

## 5. Download and Configure WordPress

Create the application directory:

```bash
sudo mkdir -p /var/www/wordpress
```

Download the latest WordPress archive:

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
```

Extract the archive:

```bash
tar -xzf latest.tar.gz
```

Copy the application files:

```bash
sudo cp -a /tmp/wordpress/. /var/www/wordpress/
```

### Configure WordPress

Create the configuration file:

```bash
cd /var/www/wordpress
sudo cp wp-config-sample.php wp-config.php
```

Edit the configuration:

```bash
sudo vim wp-config.php
```

Update the database settings:

```php
define( 'DB_NAME', 'wordpress_db' );
define( 'DB_USER', 'wordpress_user' );
define( 'DB_PASSWORD', 'REPLACE_WITH_A_STRONG_PASSWORD' );
define( 'DB_HOST', 'localhost' );
```

For production, also configure unique authentication keys and salts using the official WordPress secret-key service. Do not commit real secrets to GitHub.

## 6. Configure Apache Virtual Hosting

RHEL uses `/etc/httpd/conf.d/` to load additional Apache configuration files ending in `.conf`.

Unlike Debian-based distributions, RHEL does not use `a2ensite` or `a2dissite` by default.

### Disable the default welcome page

If the default welcome page configuration is present, disable it:

```bash
sudo mv /etc/httpd/conf.d/welcome.conf \
/etc/httpd/conf.d/welcome.conf.disabled
```

### Create the WordPress virtual host

Create the configuration file:

```bash
sudo vim /etc/httpd/conf.d/wordpress.conf
```

Add the following configuration:

```apache
<VirtualHost *:80>

    ServerName yourdomain.com
    ServerAlias www.yourdomain.com

    DocumentRoot /var/www/wordpress

    <Directory /var/www/wordpress>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog /var/log/httpd/wordpress-error.log
    CustomLog /var/log/httpd/wordpress-access.log combined

</VirtualHost>
```

Replace the domain names with your actual domain or server hostname.

**Note:** `AllowOverride All` enables WordPress `.htaccess` rules, including permalink rewriting.

## 7. Configure Linux File Permissions (DAC)

On RHEL, the Apache service normally runs under the `apache` account.

Set ownership of the WordPress directory:

```bash
sudo chown -R apache:apache /var/www/wordpress
```

Set directory permissions:

```bash
sudo find /var/www/wordpress -type d \
-exec chmod 755 {} \;
```

Set file permissions:

```bash
sudo find /var/www/wordpress -type f \
-exec chmod 644 {} \;
```

These permissions provide a basic starting point. For stronger production security, consider separating deployment ownership from the Apache runtime account and granting write access only to the directories that require it.

## 8. Configure SELinux

SELinux should remain in Enforcing mode.

Check its current status:

```bash
getenforce
```

Expected output:

```text
Enforcing
```

Install the SELinux management utilities if necessary:

```bash
sudo dnf install -y policycoreutils-python-utils
```

### Configure WordPress content labels

Assign the read-only web-content type to the application tree:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t \
"/var/www/wordpress(/.*)?"
```

Allow Apache to write to the uploads directory:

```bash
sudo semanage fcontext -a -t httpd_sys_rw_content_t \
"/var/www/wordpress/wp-content/uploads(/.*)?"
```

Apply the SELinux labels:

```bash
sudo restorecon -Rv /var/www/wordpress
```

**Important:** If WordPress must install plugins or themes through its administration interface, additional write access may be necessary. Grant it only to the specific directories and operations required.

### Configure SELinux network access

Allow Apache to communicate with the database:

```bash
sudo setsebool -P httpd_can_network_connect_db on
```

If WordPress needs outbound network connections for updates, APIs, or plugin downloads, you may also need:

```bash
sudo setsebool -P httpd_can_network_connect on
```

This second Boolean grants broader network access. Enable it only when required by your application.

## 9. Configure PHP-FPM and Apache Services

Enable and start PHP-FPM:

```bash
sudo systemctl enable --now php-fpm
```

Enable and start Apache:

```bash
sudo systemctl enable --now httpd
```

Verify both services:

```bash
sudo systemctl status php-fpm
sudo systemctl status httpd
```

Check the Apache configuration:

```bash
sudo httpd -t
```

Expected output:

```text
Syntax OK
```

Verify that Apache has the PHP-FPM integration configured:

```bash
sudo httpd -M | grep -E 'proxy|fcgi'
```

Also inspect the packaged PHP-FPM Apache configuration:

```bash
sudo grep -R -nE 'proxy:unix|proxy:fcgi|SetHandler' \
/etc/httpd/conf.d/
```

Ensure that PHP requests are passed to PHP-FPM rather than served as source code. Do not expose the site publicly until this has been verified.

Restart the services after configuration changes:

```bash
sudo systemctl restart php-fpm
sudo systemctl restart httpd
```

## 10. Configure the Firewall

Allow HTTP traffic through the RHEL firewall:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Verify the firewall configuration:

```bash
sudo firewall-cmd --list-all
```

For HTTPS deployment, also allow the HTTPS service:

```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

## 11. Deployment Validation

Before introducing production traffic, verify the application and supporting services.

### Check service status

```bash
systemctl is-active httpd
systemctl is-active php-fpm
systemctl is-active mariadb
```

### Check Apache configuration

```bash
sudo httpd -t
```

### Check SELinux

```bash
getenforce
ls -Zd /var/www/wordpress
ls -Zd /var/www/wordpress/wp-content/uploads
```

### Check PHP-FPM

```bash
sudo systemctl status php-fpm
```

### Check database connectivity

```bash
mariadb -u wordpress_user -p wordpress_db
```

### Check application response

```bash
curl -I http://localhost/
```

Open the server IP address or configured domain in a browser and complete the WordPress installation wizard.

## 12. Troubleshooting

### Apache fails to start

```bash
sudo journalctl -u httpd -xe --no-pager
sudo httpd -t
```

### PHP-FPM service issues

```bash
sudo journalctl -u php-fpm -xe --no-pager
```

### MariaDB connection problems

```bash
sudo journalctl -u mariadb -xe --no-pager
```

### SELinux access denials

```bash
sudo ausearch -m AVC -ts recent
```

Review SELinux denial messages before changing permissions or disabling SELinux.

### Apache logs

```bash
sudo tail -f /var/log/httpd/wordpress-error.log
```

```bash
sudo tail -f /var/log/httpd/wordpress-access.log
```

## 13. Final Deployment Checklist

- [ ] RHEL 10 updated.
- [ ] Apache installed and running.
- [ ] PHP and PHP-FPM installed and running.
- [ ] MariaDB installed, secured, and running.
- [ ] WordPress database and dedicated user created.
- [ ] WordPress downloaded and configured.
- [ ] Apache virtual host configured.
- [ ] PHP-FPM integration verified.
- [ ] Linux file ownership and permissions configured.
- [ ] SELinux remains Enforcing.
- [ ] Persistent SELinux file contexts applied.
- [ ] Required SELinux Booleans configured.
- [ ] Firewall rules configured.
- [ ] Apache configuration validated.
- [ ] WordPress installation tested through a browser.

## 14. Future Improvements

The following enhancements can extend this deployment toward a more complete production architecture:

1. **HTTPS:** Configure TLS certificates using Let's Encrypt and Certbot.
2. **Automated Backups:** Create scheduled database and WordPress file backups.
3. **Monitoring:** Monitor Apache, PHP-FPM, MariaDB, CPU, memory, and disk utilization.
4. **Security:** Apply regular security updates and review WordPress plugins and themes.
5. **Recovery:** Document database restoration and full application recovery procedures.
6. **Hardening:** Implement stronger HTTP security headers, secure administrative access, and appropriate rate limiting.

## Conclusion

This project demonstrates the deployment of a WordPress application on RHEL 10 using Apache, PHP-FPM, and MariaDB.

It also provides practical experience with Linux permissions, SELinux policy management, systemd services, firewall configuration, and application troubleshooting.

These skills are relevant to Linux system administration, infrastructure engineering, and enterprise IT operations.
