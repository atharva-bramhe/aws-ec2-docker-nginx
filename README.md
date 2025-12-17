

## 1. System Update
```bash
sudo yum update -y
````

Updates all system packages.

---

## 2. Install Docker

```bash
sudo yum install docker -y
```

Installs Docker using YUM.

---

## 3. Verify Docker Installation

```bash
docker --version
```

Checks Docker version.

---

## 4. Start Docker Service

```bash
sudo systemctl start docker
```

---

## 5. Enable Docker at Boot

```bash
sudo systemctl enable docker
```

---

## 6. Check Docker Status

```bash
sudo systemctl status docker
```

---

## 7. List Docker Images

```bash
sudo docker images
```

---

## 8. Login to Docker Hub

```bash
sudo docker login
```

---

## 9. Pull NGINX Image

```bash
sudo docker pull nginx
```

---

## 10. Run NGINX Container (Port 80)

```bash
sudo docker run -d -p 80:80 nginx
```

---

## 11. List Running Containers

```bash
sudo docker container ls
```

---

## 12. Run Another NGINX Container (Port 1000)

```bash
sudo docker run -d -p 1000:80 nginx
```

---

## 13. Stop a Container

```bash
sudo docker container stop <container_id>
```

---

## 14. Start a Container

```bash
sudo docker container start <container_id>
```

---

## 15. Remove a Container

```bash
sudo docker container rm <container_id>
```

---

## 16. Remove Docker Image

```bash
sudo docker rmi nginx
```

---

## 17. Force Remove Image

```bash
sudo docker rmi nginx -f
```

---



Just tell me 🚀
