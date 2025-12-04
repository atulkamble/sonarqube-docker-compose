**production-ready `docker-compose.yml` for SonarQube (Community Edition)** along with **PostgreSQL backend**, **persistent volumes**, **ports**, **env vars**, and **startup script**.

---

# ✅ **1. docker-compose.yml **

Save this file as **docker-compose.yml**:

```yaml
version: "3.9"

services:
  postgres:
    image: postgres:15
    container_name: sonar-postgres
    restart: always
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonarpass
      POSTGRES_DB: sonarqube
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  sonarqube:
    image: sonarqube:latest
    container_name: sonarqube
    depends_on:
      - postgres
    restart: always
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://postgres:5432/sonarqube
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonarpass
    ports:
      - "9000:9000"
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs
    ulimits:
      nofile:
        soft: 65536
        hard: 65536

volumes:
  postgres_data:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
```

---

# ✅ **2. Create a startup script (optional but recommended)**

Create **init-sonar.sh**:

```bash
#!/bin/bash

echo "🔧 Setting sysctl values required for SonarQube..."
sudo sysctl -w vm.max_map_count=524288
sudo sysctl -w fs.file-max=131072

echo "🚀 Starting SonarQube using Docker Compose..."
docker compose up -d

echo "⏳ Waiting for SonarQube to start..."
sleep 30

echo "🌐 SonarQube running at: http://localhost:9000"
echo "👤 Default Credentials → admin / admin"
```

Make it executable:

```bash
chmod +x init-sonar.sh
```

---

# ✅ **3. Required system settings (SonarQube Official)**

Run these:

```bash
sudo sysctl -w vm.max_map_count=524288
sudo sysctl -w fs.file-max=131072
sudo ulimit -n 65536
sudo ulimit -u 4096
```

To make sysctl persistent:

```bash
echo "vm.max_map_count=524288" | sudo tee -a /etc/sysctl.conf
echo "fs.file-max=131072" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

---

# ✅ **4. Start SonarQube**

```bash
docker compose up -d
```

Check logs:

```bash
docker logs -f sonarqube
```

---

# ✅ **5. Access SonarQube UI**

```
http://<EC2-Public-IP>:9000
```

Default login:

```
username: admin
password: admin
```

---

# ⚡ Recommended EC2 Instance Type for Docker SonarQube

| Users             | EC2 Type  | RAM   |
| ----------------- | --------- | ----- |
| Small Teams       | t3.medium | 4 GB  |
| Mid Teams         | t3.large  | 8 GB  |
| Smooth Production | t3.xlarge | 16 GB |

---
