# How to setup two-tier application deployment on kubernetes cluster
## First setup kubernetes kubeadm cluster
Use this repository to setup kubeadm https://github.com/LondheShubham153/kubestarter/blob/main/kubeadm_installation.md

## SetUp
- First clone the code to your machine
```bash
git clone https://github.com/LondheShubham153/two-tier-flask-app.git
```
- Move to k8s directory
```bash
```
---------------------------------------------
# Kubernetes with External MySQL (EC2) - Complete Guide

## Goal

Deploy a Flask application inside Kubernetes while using a MySQL
database installed directly on an EC2 instance.

## Step 1: Install MySQL on EC2

``` bash
sudo apt update
sudo apt install mysql-server -y
sudo systemctl enable mysql
sudo systemctl start mysql
sudo systemctl status mysql

# Login
sudo mysql
```

## Step 2: Create Database

``` sql
CREATE DATABASE mydb;
SHOW DATABASES;
```

## Step 3: Create Application Useer

``` sql
CREATE USER 'flaskuser'@'%' IDENTIFIED BY 'admin';
GRANT ALL PRIVILEGES ON mydb.* TO 'flaskuser'@'%';
FLUSH PRIVILEGES;
EXIT;
```

## Step 4: Allow Remote Connections

Edit:

``` bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Change:

``` ini
bind-address = 127.0.0.1
```

to

``` ini
bind-address = 0.0.0.0
```

Restart:

``` bash
sudo systemctl restart mysql
sudo ss -tlnp | grep 3306
```

Expected:

``` text
0.0.0.0:3306
```

## Step 5: Create Application Table

``` sql
USE mydb;

CREATE TABLE messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    message TEXT
);

SHOW TABLES;

INSERT INTO messages(message)
VALUES ('Hello from MySQL');

SELECT * FROM messages;
```

------------------------------------------------------------------------

# Fully Commented Kubernetes Manifest

``` yaml
# ==============================
# Deployment
# ==============================

apiVersion: apps/v1                  # Deployment API version
kind: Deployment                     # Create a Deployment resource

metadata:
  creationTimestamp: null            # Ignored by Kubernetes
  labels:
    app: twotierappdepl              # Deployment label
  name: twotierappdepl               # Deployment name

spec:
  replicas: 1                        # Create one Flask Pod

  selector:
    matchLabels:
      app: twotierappdepl            # Deployment manages Pods having this label

  template:

    metadata:
      creationTimestamp: null
      labels:
        app: twotierappdepl          # Pod label

    spec:
      containers:

      - image: formycore/flaskapp:v3005   # Flask Docker image

        name: flaskapp                    # Container name

        ports:
          - containerPort: 5000           # Flask listens on port 5000

        env:

          # Connect using Kubernetes Service name.
          # DNS:
          #
          # mysql
          #   ↓
          # ClusterIP
          #   ↓
          # Endpoints
          #   ↓
          # EC2 MySQL
          #
          - name: MYSQL_HOST
            value: "mysql"

          - name: MYSQL_USER
            value: flaskuser

          - name: MYSQL_DB
            value: mydb

          # Use Secret in production.
          - name: MYSQL_PASSWORD
            value: admin

---
# ==============================
# MySQL Service
# ==============================

apiVersion: v1
kind: Service

metadata:
  name: mysql

spec:

  # Service port
  ports:
    - port: 3306

# No selector because MySQL is NOT running inside Kubernetes.

---
# ==============================
# External MySQL Endpoints
# ==============================

apiVersion: v1
kind: Endpoints

metadata:
  name: mysql          # Must match the Service name

subsets:

- addresses:

  # EC2 public IP where MySQL is installed.
  - ip: xx.xx.xx.xx

  ports:
  - port: 3306

# Traffic Flow
#
# Flask Pod
#     ↓
# Service(mysql)
#     ↓
# Endpoints
#     ↓
# EC2 MySQL

---
# ==============================
# Flask Service
# ==============================

apiVersion: v1
kind: Service

metadata:
  name: twotierappsvc

spec:

  selector:
    app: twotierappdepl

  ports:

    - port: 80

      targetPort: 5000

  # Expose Flask outside Kubernetes
  type: NodePort
```

## Architecture

``` text
Browser
   │
NodePort Service (twotierappsvc)
   │
Flask Pod
   │
MYSQL_HOST=mysql
   │
Service (mysql)
   │
Endpoints
   │
EC2 MySQL Server
```

## Key Concepts

### Flask inside Kubernetes + MySQL on EC2

Need:

-   Deployment
-   Flask Service
-   MySQL Service
-   MySQL Endpoints

### Flask on EC2 + MySQL on EC2

Need:

-   No Deployment
-   No Kubernetes Services
-   No Endpoints

Everything communicates directly on the EC2 host.

### Golden Rule

-   Applications running inside Kubernetes need a workload resource such
    as a Deployment.
-   Applications running outside Kubernetes do not need a Deployment.
-   Service + Endpoints let Kubernetes applications access external
    services using a stable DNS name instead of hardcoded IP addresses.
