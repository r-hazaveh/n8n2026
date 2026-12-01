# نصب Dify با Docker روی سرور خام (IP: 82.115.13.194)

این راهنما به شما کمک می‌کند Dify را بدون دامنه و HTTPS، فقط روی IP سرور نصب و اجرا کنید.

---

## 1. نصب Docker و Docker Compose

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ca-certificates curl gnupg lsb-release
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
| sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

docker --version
docker compose version
```

---

## 2. دریافت Dify

```bash
git clone https://github.com/langgenius/dify.git
cd dify/docker
cp .env.example .env
```

---

## 3. تنظیم فایل `.env`

فایل `.env` را ویرایش کنید و مقادیر زیر را قرار دهید:

```env
EXPOSE_NGINX_PORT=80
EXPOSE_NGINX_SSL_PORT=0

APP_WEB_URL=http://82.115.13.194
CONSOLE_WEB_URL=http://82.115.13.194
SERVICE_API_URL=http://82.115.13.194

DB_USERNAME=dify
DB_PASSWORD=ChangeMeStrong
DB_HOST=db
DB_PORT=5432
DB_DATABASE=dify

REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=ChangeMeStrong

CELERY_BROKER_URL=redis://:${REDIS_PASSWORD}@redis:6379/1

STORAGE_TYPE=local
STORAGE_LOCAL_PATH=storage
```

> توجه: حتماً مقادیر `DB_PASSWORD` و `REDIS_PASSWORD` را با رمز قوی جایگزین کنید.

---

## 4. باز کردن پورت و اجرای سرویس‌ها

```bash
sudo ufw allow 80/tcp || true
docker compose up -d
docker compose ps
```

---

## 5. دسترسی به Dify

- در مرورگر باز کنید:  
  **http://82.115.13.194**

- برای ریست پسورد ادمین (در صورت نیاز):  
  ```bash
  docker exec -it docker-api-1 flask reset-password
  ```

---

## 6. تست سلامت API

```bash
curl -i http://82.115.13.194/api/health
