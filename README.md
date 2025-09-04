# Windows 10 Codespace

> Run Windows 10 in GitHub Codespaces using Docker. Suitable for testing, application exploration, and RDP access.

---

## 🚀 Features

* Windows 10 container based on `dockurr/windows`
* Access via **RDP (3389)** or **Web GUI (8006)**
* Configurable RAM, CPU, and disk sizes
* Persistent storage with `DISK_SIZE` and `DISK2_SIZE`

---

## 📦 Setup

### 1. Update & Upgrade System

```bash
sudo apt update -y && sudo apt upgrade -y
```

---

### 2. Create Project Directory (Optional)

```bash
mkdir -p ~/win10-codespace
cd ~/win10-codespace
```

---

### 3. Create `docker-compose.yml`

```bash
echo 'services:
  windows:
    image: dockurr/windows
    container_name: windows
    environment:
      VERSION: "10"
      USERNAME: "kidd"
      PASSWORD: "admin@123"
      RAM_SIZE: "8G"
      CPU_CORES: "4"
      DISK_SIZE: "400G"
      DISK2_SIZE: "100G"
    devices:
      - /dev/kvm
      - /dev/net/tun
    cap_add:
      - NET_ADMIN
    ports:
      - "8006:8006"
      - "3389:3389/tcp"
      - "3389:3389/udp"
    stop_grace_period: 2m' > docker-compose.yml
```

---

### 4. Build & Run Container

```bash
docker compose up -d
```

Check logs:

```bash
docker logs -f windows
```

Stop container:

```bash
docker stop windows
```

---

## 🔌 Access Windows 10

* **Web GUI** → `http://localhost:8006`
* **RDP** → `localhost:3389`

  * Username: `kidd`
  * Password: `admin@123`

---

## ⚠️ Notes

* Requires Codespaces with **Docker enabled** and sufficient resources (≥ 4 CPUs, ≥ 8GB RAM).
* Performance depends on your Codespaces quota.
* If RDP fails, use the web interface on port `8006`.

---

## 🔗 References

* [Dockurr/Windows Image](https://github.com/dockurr/windows)
* [GitHub Codespaces Documentation](https://docs.github.com/en/codespaces)

---

Do you also want me to expand this with a **Troubleshooting section** (KVM errors, RDP connection issues, disk full) or leave it as a lean setup guide?
