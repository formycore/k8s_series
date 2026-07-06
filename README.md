# Two-Tier Flask + MySQL Application

Welcome! This project is a beginner-friendly example of a two-tier application:

- A Flask web app that serves the UI and handles user requests
- A MySQL database that stores the submitted messages

It can be run locally with Docker Compose or deployed to Kubernetes with MySQL running on an EC2 instance.

---

## 1. Architecture at a Glance

```mermaid
flowchart LR
    User[Browser / User] -->|HTTP| FlaskService[Service: twotierappsvc]
    FlaskService --> FlaskPod[Flask Pod / Container]
    FlaskPod -->|MYSQL_HOST=mysql| MySQLService[Service: mysql]
    MySQLService --> Endpoints[Endpoints -> EC2 MySQL]
    Endpoints --> DB[(MySQL Database)]
```

### What each part does

- Flask app: displays the form and messages, and accepts new submissions
- MySQL database: stores the messages
- Service: gives the app a stable network endpoint inside Kubernetes
- Endpoints: connect the Kubernetes service name to an external MySQL server

---

## 2. Main Endpoints

The Flask app exposes these routes:

| Method | Path | What it does |
|---|---|---|
| GET | `/` | Loads the homepage and shows all stored messages |
| POST | `/submit` | Accepts a new message and saves it to the database |

### Example usage

- Open the app in your browser at `http://localhost` or `http://<node-ip>`
- Submit a message through the form on the homepage
- The message is stored in MySQL and shown again when the page reloads

---

## 3. Services Used in This Project

### Application service

- `twotierappsvc`
- Exposes the Flask application to users
- In this setup it is usually exposed as a `NodePort` service

### MySQL service

- `mysql`
- Provides a stable internal DNS name for the database
- This is especially useful inside Kubernetes because the Flask pod can access MySQL using the name `mysql`

### MySQL endpoints

- Used when MySQL is running outside Kubernetes, such as on an EC2 instance
- The `mysql` service points to the EC2 database through `Endpoints`
- This avoids hardcoding the EC2 IP address into the application

---

## 4. Quick Start with Docker Compose

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### Step 2: Create the environment file

```bash
touch .env
```

Add the following content:

```env
MYSQL_HOST=mysql
MYSQL_USER=your_username
MYSQL_PASSWORD=your_password
MYSQL_DB=your_database
```

### Step 3: Start the containers

```bash
docker-compose up --build
```

### Step 4: Create the database table

Open a MySQL client or use the container shell and run:

```sql
CREATE TABLE messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    message TEXT
);
```

### Step 5: Open the app

- Frontend: `http://localhost`
- Backend: `http://localhost:5000`

---

## 5. Running Without Docker Compose

### Build the app image

```bash
docker build -t flaskapp .
```

### Create a Docker network

```bash
docker network create twotier
```

### Run MySQL container

```bash
docker run -d \
    --name mysql \
    -v mysql-data:/var/lib/mysql \
    --network=twotier \
    -e MYSQL_DATABASE=mydb \
    -e MYSQL_ROOT_PASSWORD=admin \
    -p 3306:3306 \
    mysql:5.7
```

### Run the Flask container

```bash
docker run -d \
    --name flaskapp \
    --network=twotier \
    -e MYSQL_HOST=mysql \
    -e MYSQL_USER=root \
    -e MYSQL_PASSWORD=admin \
    -e MYSQL_DB=mydb \
    -p 5000:5000 \
    flaskapp:latest
```

---

## 6. Kubernetes Deployment with MySQL on EC2

This setup is useful when you want the Flask app to run inside Kubernetes while the database remains on an EC2 machine.

### Step 1: Install MySQL on EC2

```bash
sudo apt update
sudo apt install mysql-server -y
sudo systemctl enable mysql
sudo systemctl start mysql
sudo systemctl status mysql
```

### Step 2: Create the database and user

```sql
CREATE DATABASE mydb;
CREATE USER 'flaskuser'@'%' IDENTIFIED BY 'admin';
GRANT ALL PRIVILEGES ON mydb.* TO 'flaskuser'@'%';
FLUSH PRIVILEGES;
```

### Step 3: Allow remote MySQL access

Edit the MySQL config:

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Change:

```ini
bind-address = 127.0.0.1
```

to:

```ini
bind-address = 0.0.0.0
```

Restart MySQL:

```bash
sudo systemctl restart mysql
sudo ss -tlnp | grep 3306
```

### Step 4: Create the application table

```sql
USE mydb;

CREATE TABLE messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    message TEXT
);
```

### Step 5: Apply Kubernetes manifests

Use the manifests in the `k8s` folder to deploy the application and connect it to MySQL.

```bash
kubectl apply -f k8s/
```

---

## 7. Why Services and Endpoints Matter

A Kubernetes `Service` gives your app a stable DNS name, such as `mysql`, even if the actual pod or server changes.

In this project:

- The Flask pod uses the service name `mysql` to reach the database
- The `Endpoints` object connects that service name to the real EC2 MySQL IP
- This makes the app easier to maintain and avoids hardcoding IP addresses

---

## 8. Notes for Beginners

- Replace placeholder values such as `your_username` and `your_password` with your real credentials
- For production, avoid hardcoded passwords and use Kubernetes secrets
- The app is intended for learning and demos, not as a production-ready security setup

If you are new to this project, start with the Docker Compose section first, then move to Kubernetes once you understand the basic flow.
