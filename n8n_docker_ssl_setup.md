# n8n Deployment with Docker, Nginx Reverse Proxy, and Let's Encrypt SSL

This guide explains step-by-step how to install Docker, run n8n with Docker Compose, configure Nginx as a reverse proxy, and secure it with Let's Encrypt SSL.

---

## 1. Install Docker and Docker Compose

# n8n Deployment with Docker, Nginx Reverse Proxy, and Let's Encrypt SSL

This guide explains step-by-step how to install Docker, run n8n with Docker Compose, configure Nginx as a reverse proxy, and secure it with Let's Encrypt SSL.

---

## 1. Install Docker and Docker Compose

```bash
apt update && apt upgrade -y
apt install -y ca-certificates curl gnupg lsb-release
mkdir -p /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
| tee /etc/apt/sources.list.d/docker.list > /dev/null

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

docker --version
docker compose version

---

## 2. Create Project Directory

mkdir -p ~/n8n/{nginx/conf.d,nginx/html,letsencrypt,n8n_data}
chown -R 1000:1000 ~/n8n/n8n_data   # fix n8n permissions
cd ~/n8n
---

## 3. Create `docker-compose.yml`

cat > ~/n8n/docker-compose.yml <<'YAML'
services:
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    environment:
      - TZ=Asia/Tehran
      - N8N_HOST=test.llmfarsi.ir
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://test.llmfarsi.ir/
      - DB_SQLITE_POOL_SIZE=3
      - N8N_RUNNERS_ENABLED=true
      - N8N_BLOCK_ENV_ACCESS_IN_NODE=true
    volumes:
      - ./n8n_data:/home/node/.n8n
    networks: [n8n-net]

  nginx:
    image: nginx:stable
    restart: unless-stopped
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./nginx/html:/usr/share/nginx/html
      - ./letsencrypt:/etc/letsencrypt
    ports:
      - "80:80"
      - "443:443"
    networks: [n8n-net]

networks:
  n8n-net:
    driver: bridge
YAML

---

## 4. Temporary HTTP-only Nginx Config

cat > ~/n8n/nginx/conf.d/test.llmfarsi.ir.conf <<'EOF'
server {
    listen 80;
    server_name test.llmfarsi.ir;

    location /.well-known/acme-challenge/ {
        root /usr/share/nginx/html;
    }

    location / {
        proxy_pass         http://n8n:5678;
        proxy_http_version 1.1;
        proxy_set_header   Host               $host;
        proxy_set_header   X-Real-IP          $remote_addr;
        proxy_set_header   X-Forwarded-For    $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto  http;
        proxy_set_header   Connection         keep-alive;
        proxy_read_timeout 300;
        proxy_connect_timeout 60;
        client_max_body_size 20m;
    }
}
EOF

---

## 5. Start Nginx and n8n

cd ~/n8n
docker compose up -d
docker compose ps
docker compose logs -f nginx

curl -vI -H "Host: test.llmfarsi.ir" http://127.0.0.1

```

docker run --rm \
  -v ~/n8n/letsencrypt:/etc/letsencrypt \
  -v ~/n8n/nginx/html:/usr/share/nginx/html \
  certbot/certbot certonly --webroot \
  -w /usr/share/nginx/html \
  -d test.llmfarsi.ir \
  --email soheil.tehranipoor@yahoo.com \
  --agree-tos --no-eff-email --non-interactive --verbose

# verify cert files exist
ls -l ~/n8n/letsencrypt/live/test.llmfarsi.ir/{fullchain.pem,privkey.pem}

---

## 6. Obtain Let's Encrypt SSL Certificate

```bash
docker run --rm \
  -v ~/n8n/letsencrypt:/etc/letsencrypt \
  -v ~/n8n/nginx/html:/usr/share/nginx/html \
  certbot/certbot certonly --webroot \
  -w /usr/share/nginx/html \
  -d test.llmfarsi.ir \
  --email soheil.tehranipoor@yahoo.com \
  --agree-tos --no-eff-email --non-interactive --verbose

# verify cert files
ls -l ~/n8n/letsencrypt/live/test.llmfarsi.ir/{fullchain.pem,privkey.pem}

```

---

## 7. Final HTTPS Nginx Config

cat > ~/n8n/nginx/conf.d/test.llmfarsi.ir.conf <<'EOF'
server {
    listen 80;
    server_name test.llmfarsi.ir;
    location /.well-known/acme-challenge/ { root /usr/share/nginx/html; }
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name test.llmfarsi.ir;

    ssl_certificate     /etc/letsencrypt/live/test.llmfarsi.ir/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/test.llmfarsi.ir/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        proxy_pass         http://n8n:5678;
        proxy_http_version 1.1;
        proxy_set_header   Host               $host;
        proxy_set_header   X-Real-IP          $remote_addr;
        proxy_set_header   X-Forwarded-For    $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto  https;
        proxy_set_header   Connection         keep-alive;
        proxy_read_timeout 300;
        proxy_connect_timeout 60;
        client_max_body_size 20m;
    }
}
EOF

---

## 8. Reload Nginx

```bash
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload


```

---

## 9. Verify HTTPS

```bash
curl -I https://test.llmfarsi.ir
# or with verbose TLS details
curl -vkI https://test.llmfarsi.ir

```

If successful, you should see HTTP/1.1 200 OK with TLS connection.

