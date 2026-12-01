# Deployment Guide (Next.js + Nginx Reverse Proxy)

This guide covers deploying **WorkOrbit (next-tracker)** behind an **Nginx** reverse proxy.

---

## 1. Prerequisites

- **Node.js** 20+ and `npm`
- **Nginx** installed on the host server
- **Database**: PostgreSQL (recommended for production) or SQLite
- **Process Manager** (optional, recommended): `pm2` (`npm install -g pm2`)

---

## 2. Environment Configuration

1. Navigate to the app directory:
   ```bash
   cd next-tracker
   ```
2. Copy `.env.example` to `.env` and fill in your production values:
   ```bash
   cp .env.example .env
   ```
3. Key environment variables to configure in `.env`:
   - `DATABASE_URL`: PostgreSQL connection string (e.g., `postgresql://user:password@localhost:5432/timetracker?schema=public`) or `file:./dev.db` for SQLite.
   - `AUTH_SECRET`: A strong random secret (`openssl rand -base64 32`).
   - `AUTH_URL`: The public URL served by Nginx (e.g., `https://tracker.yourdomain.com`).
   - `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_TENANT_ID`, `MICROSOFT_REDIRECT_URI`: Required if using Azure AD / Microsoft SSO (`https://tracker.yourdomain.com/api/auth/callback/azure-ad`).

---

## 3. Database & Application Setup

Install dependencies, generate the Prisma client, and sync the database schema:

```bash
cd next-tracker
npm install
npx prisma generate
npx prisma db push
```

> **Note:** If you are using PostgreSQL in production, ensure `provider = "postgresql"` is set in `next-tracker/prisma/schema.prisma`.

---

## 4. Start the Application

### Option A: Using PM2 (Recommended for bare-metal/VM)

```bash
cd next-tracker
pm2 start npm --name "workorbit" -- run start
pm2 save
```

*(If running in dev mode temporarily, use `run dev` instead of `run start`.)*

### Option B: Using Docker

If you have `docker-compose.yml` configured, start the containers:

```bash
docker compose up -d --build
```

---

## 5. Nginx Reverse Proxy Configuration

Create an Nginx site configuration (e.g., `/etc/nginx/sites-available/workorbit`):

```nginx
server {
    listen 80;
    server_name tracker.yourdomain.com;

    # Redirect HTTP to HTTPS (uncomment once SSL is configured)
    # return 301 https://$host$request_uri;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

> **Important:** `X-Forwarded-Proto` and `X-Forwarded-Host` are required so NextAuth (`trustHost: true`) generates the correct callback and redirect URLs.

Enable the site and reload Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/workorbit /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Adding HTTPS with Certbot (Optional)

```bash
sudo certbot --nginx -d tracker.yourdomain.com
```
