# Flask App with MySQL Docker Setup

This repository contains a simple Flask application that stores and displays messages in a MySQL database. The README below combines the original Docker-based setup with the Kubernetes and EC2-based deployment steps from the Kubernetes guide.

## Branch Note

This branch is prepared for the EC2 + MySQL demo setup and includes the Kubernetes and deployment notes used for this walkthrough.

## Prerequisites

Before you begin, make sure you have the following installed:

- Docker
- Docker Compose
- Git (optional, for cloning the repository)
- Kubernetes tools such as kubectl, if you plan to deploy on a Kubernetes cluster

## Docker Compose Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Navigate to the project directory:

   ```bash
   cd your-repo-name
   ```

3. Create a `.env` file in the project directory to store your MySQL environment variables:

   ```bash
   touch .env
   ```

4. Open the `.env` file and add your MySQL configuration:

   ```env
   MYSQL_HOST=mysql
   MYSQL_USER=your_username
   MYSQL_PASSWORD=your_password
   MYSQL_DB=your_database
   ```

## Usage with Docker Compose

1. Start the containers:

   ```bash
   docker-compose up --build
   ```

2. Access the Flask app in your browser:

   - Frontend: http://localhost
   - Backend: http://localhost:5000

3. Create the `messages` table in your MySQL database:

   ```sql
   CREATE TABLE messages (
       id INT AUTO_INCREMENT PRIMARY KEY,
       message TEXT
   );
   ```

4. Interact with the app:

   - Visit http://localhost to see the frontend and submit new messages.
   - Visit http://localhost:5000/insert_sql to insert a message directly into the `messages` table via SQL.

## Cleaning Up

To stop and remove the containers, press `Ctrl+C` in the terminal where they are running, or run:

```bash
docker-compose down
```

## Running Without Docker Compose

If you want to run the app manually with Docker:

1. Build the backend image:

   ```bash
   docker build -t flaskapp .
   ```

2. Create a Docker network:

   ```bash
   docker network create twotier
   ```

3. Run MySQL:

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

4. Run the Flask app:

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

## Kubernetes Deployment with External MySQL on EC2

The Kubernetes manifests for this application are stored in the `k8s` directory. This section combines the deployment notes from the Kubernetes guide.

### Step 1: Install MySQL on EC2

```bash
sudo apt update
sudo apt install mysql-server -y
sudo systemctl enable mysql
sudo systemctl start mysql
sudo systemctl status mysql

# Login
sudo mysql
```

### Step 2: Create the Database

```sql
CREATE DATABASE mydb;
SHOW DATABASES;
```

### Step 3: Create an Application User

```sql
CREATE USER 'flaskuser'@'%' IDENTIFIED BY 'admin';
GRANT ALL PRIVILEGES ON mydb.* TO 'flaskuser'@'%';
FLUSH PRIVILEGES;
EXIT;
```

### Step 4: Allow Remote Connections

Edit the MySQL configuration file:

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

Expected output:

```text
0.0.0.0:3306
```

### Step 5: Create the Application Table

```sql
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

### Kubernetes Deployment Notes

- The Flask app is deployed as a Kubernetes Deployment.
- A Kubernetes Service exposes the app internally.
- An Endpoints resource points the MySQL service name to the external EC2 MySQL instance.
- The manifests in the `k8s` folder can be applied with `kubectl apply -f k8s/`.

## Notes

- Replace placeholders such as `your_username`, `your_password`, and `your_database` with your actual MySQL configuration.
- This is a basic demonstration setup. In production, follow security best practices and avoid hardcoded passwords.
- Be cautious when running SQL commands directly. Validate and sanitize user input to prevent SQL injection.
- If you encounter issues, check Docker or Kubernetes logs for troubleshooting details.

