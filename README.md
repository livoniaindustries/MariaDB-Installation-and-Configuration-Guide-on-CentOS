# MariaDB Installation and Configuration Guide on CentOS

**📌 About MariaDB:** MariaDB is a free database management system (DBMS), a branch from MySQL. MariaDB is already part of the standard CentOS repository, version 5.5 in CentOS 7 and 10.3 in CentOS 8.

## Basic Installation (Default Version)

```
# Install packages
sudo yum install mariadb-server

# Launch MariaDB
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

## Installing MariaDB 10.3 on CentOS 7

**Note:** Version 5.5 is currently outdated. If you need MariaDB 10.3 on CentOS 7, follow these steps.

### Step 1: Create Repository File

Create a new file at `/etc/yum.repos.d/MariaDB.repo` with the following content:

\# MariaDB 10.3 CentOS repository list - created 2018-05-25 19:02 UTC  
\# http://downloads.mariadb.org/mariadb/repositories/  
  
\[mariadb\]  
name = MariaDB  
baseurl = http://yum.mariadb.org/10.3/centos7-amd64  
gpgkey = https://yum.mariadb.org/RPM-GPG-KEY-MariaDB  
gpgcheck = 1

Or create it with a single command:

```
sudo cat > /etc/yum.repos.d/MariaDB.repo << 'EOF'
# MariaDB 10.3 CentOS repository list
# http://downloads.mariadb.org/mariadb/repositories/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.3/centos7-amd64
gpgkey = https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck = 1
EOF
```

### Step 2: Install MariaDB 10.3

```
sudo yum install mariadb-server
```

## Post-Installation Configuration

### Check MariaDB Status

```
sudo systemctl status mariadb
```

### Secure the Installation

```
# Set root password and secure installation
sudo mysql_secure_installation
```

This interactive script will help you to:

*   Set root password
*   Remove anonymous users
*   Disallow root login remotely
*   Remove test database
*   Reload privilege tables

## Basic Database Management

### Connect to MariaDB

```
mysql -u root -p
```

### Create a New Database

```
CREATE DATABASE database_name;
```

### Create a New User

```
CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';
```

### Grant Privileges

```
GRANT ALL ON database_name.* TO 'username'@'localhost';
FLUSH PRIVILEGES;
```

## Complete Example

```
# Connect to MariaDB as root
mysql -u root -p

# Create a database for your application
CREATE DATABASE myapp_db;

# Create a user for the application
CREATE USER 'myapp_user'@'localhost' IDENTIFIED BY 'SecurePassword123!';

# Grant all privileges on the database to the user
GRANT ALL ON myapp_db.* TO 'myapp_user'@'localhost';

# Apply changes
FLUSH PRIVILEGES;

# Exit MariaDB
EXIT;
```

## Useful Commands

| Command | Description |
| --- | --- |
| `sudo systemctl start mariadb` | Start MariaDB service |
| `sudo systemctl stop mariadb` | Stop MariaDB service |
| `sudo systemctl restart mariadb` | Restart MariaDB service |
| `sudo systemctl enable mariadb` | Enable MariaDB to start on boot |
| `sudo systemctl disable mariadb` | Disable MariaDB from starting on boot |
| `mysql -u root -p` | Connect to MariaDB as root |
| `mysqladmin -u root -p version` | Check MariaDB version |
| `SHOW DATABASES;` | List all databases (in MySQL prompt) |
| `SELECT USER, HOST FROM mysql.user;` | List all users (in MySQL prompt) |

## Troubleshooting

**Common Issues:**

*   **Can't connect to local MySQL server:** Ensure MariaDB is running: `sudo systemctl status mariadb`
*   **Access denied for user:** Check username/password and ensure user has proper host permissions
*   **Repository errors:** Verify the repository file syntax and GPG key
*   **Port conflicts:** MariaDB default port is 3306, ensure it's not blocked by firewall

### Firewall Configuration

If you need to access MariaDB remotely, configure the firewall:

```
# Allow MariaDB port (if using firewalld)
sudo firewall-cmd --permanent --add-service=mysql
sudo firewall-cmd --reload

# Or allow specific port
sudo firewall-cmd --permanent --add-port=3306/tcp
sudo firewall-cmd --reload
```

## Uninstalling MariaDB

```
# Stop MariaDB service
sudo systemctl stop mariadb

# Remove packages
sudo yum remove mariadb-server mariadb

# Remove data directory (backup first if needed)
sudo rm -rf /var/lib/mysql

# Remove configuration files
sudo rm -f /etc/my.cnf /etc/my.cnf.d/*
```
