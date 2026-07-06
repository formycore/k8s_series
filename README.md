# Fully Commented Kubernetes Manifest

### Check only **k8s/twotierapp.yaml** for the complete manifest. The following is a fully commented version of the same manifest.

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
