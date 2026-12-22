# QueryX — Amazon Linux EC2 Deployment Guide

This guide provides step-by-step instructions to deploy the **QueryX** application (FastAPI Backend + React Frontend + SQLite Database) on an **AWS EC2** instance running **Amazon Linux 2023 (AL2023)** or **Amazon Linux 2 (AL2)** using **Nginx** as a reverse proxy and **systemd** for background service management.

---

## 🏗️ Architecture Overview on EC2

```
                           [ User Browser ]
                                  │
                       HTTP (80) / HTTPS (443)
                                  │
                                  ▼
                         [ Nginx Web Server ]
                          /                \
        Static Assets    /                  \  API Requests (/api/*)
                        ▼                    ▼
          [ React Frontend Build ]    [ FastAPI Backend (Uvicorn) ]
         (/home/ec2-user/QueryX/        (127.0.0.1:8000 managed
            frontend/dist)                by systemd)
                                                 │
                                                 ▼
                                        [ SQLite Database & LLM APIs ]
```

---

## 📋 Prerequisites

- An **AWS Account**.
- An SSH Key Pair (`.pem` file) downloaded to your local machine.
- An API Key from **Google Gemini**, **OpenAI**, or **Groq** (optional if running in `mock` mode).
- (Optional) A registered Domain Name pointing to your EC2 Elastic IP address.

---

## 🚀 Step 1: Launch & Configure AWS EC2 Instance

1. Log into the AWS Management Console and open the **EC2 Dashboard**.
2. Click **Launch Instance** and configure:
   - **Name**: `QueryX-Server`
   - **AMI**: **Amazon Linux 2023 AMI** (AL2023) 64-bit (x86_64)
   - **Instance Type**: `t3.micro` (Free tier eligible) or `t3.small` / `t3.medium` (Recommended for production).
   - **Key Pair**: Select your existing `.pem` key pair or create a new one.
   - **Network Settings (Security Group Rules)**:
     - Allow **SSH** (`22`) from your IP or Anywhere (`0.0.0.0/0`).
     - Allow **HTTP** (`80`) from Anywhere (`0.0.0.0/0`).
     - Allow **HTTPS** (`443`) from Anywhere (`0.0.0.0/0`).
3. Click **Launch Instance**.
4. (Recommended) Allocate an **Elastic IP** and associate it with your EC2 instance so the IP address remains fixed across restarts.

---

## 🔑 Step 2: Connect to your EC2 Instance

Open your local terminal/PowerShell and connect to your EC2 instance via SSH using default username `ec2-user`:

```bash
chmod 400 /path/to/your-key.pem
ssh -i /path/to/your-key.pem ec2-user@<YOUR-EC2-PUBLIC-IP>
```

---

## 📦 Step 3: Install System Dependencies on Amazon Linux

Update `dnf` packages and install **Python 3**, **Node.js**, **Nginx**, **Git**, and compilation tools:

```bash
# 1. Update system packages
sudo dnf update -y

# 2. Install Development Tools, Git, Python 3, Pip, and Nginx
sudo dnf install -y python3 python3-pip git curl nginx gcc

# 3. Install Node.js 20 & npm (Node.js 20 is available directly in AL2023 repos)
sudo dnf install -y nodejs npm

# (Alternative via NVM if specific version required):
# curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
# source ~/.bashrc
# nvm install 20

# 4. Verify installations
python3 --version
node -v
npm -v
nginx -v
```

---

## 📂 Step 4: Clone the Project Repository

Clone your repository to the home directory `/home/ec2-user`:

```bash
# Navigate to ec2-user home directory
cd /home/ec2-user

# Clone the repository
git clone https://github.com/your-username/QueryX.git

# Navigate into project directory
cd QueryX
```

---

## ⚙️ Step 5: Configure Backend & Environment Variables

1. Create a Python Virtual Environment and install backend dependencies:

```bash
cd /home/ec2-user/QueryX

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Upgrade pip and install requirements
pip install --upgrade pip
pip install -r requirements.txt
```

2. Create the production `.env` file:

```bash
cp .env.example .env
nano .env
```

Set your configuration values inside `.env`:

```ini
# LLM Provider: 'gemini', 'openai', 'groq', or 'mock'
LLM_PROVIDER=gemini

# Google Gemini API Key
GEMINI_API_KEY=your_actual_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash

# OpenAI API Key (if using openai provider)
OPENAI_API_KEY=your_openai_api_key_here

# Groq API Key (if using groq provider)
GROQ_API_KEY=your_groq_api_key_here

# Database Configuration
DATABASE_PATH=database/company.db

# Server Configuration
HOST=127.0.0.1
PORT=8000
```

Press `Ctrl + O` then `Enter` to save, and `Ctrl + X` to exit `nano`.

3. Test FastAPI manually to ensure there are no errors:

```bash
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

*(Press `Ctrl + C` to stop after verifying it starts clean).*

---

## 🔄 Step 6: Create Systemd Service for FastAPI Backend

Configure a `systemd` service running under `ec2-user` to keep FastAPI running continuously in the background:

1. Create a systemd service file:

```bash
sudo nano /etc/systemd/system/queryx-backend.service
```

2. Paste the following configuration:

```ini
[Unit]
Description=QueryX FastAPI Backend Service
After=network.target

[Service]
User=ec2-user
Group=ec2-user
WorkingDirectory=/home/ec2-user/QueryX
ExecStart=/home/ec2-user/QueryX/venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8000 --workers 4
Restart=always
RestartSec=5
EnvironmentFile=/home/ec2-user/QueryX/.env

[Install]
WantedBy=multi-user.target
```

3. Reload daemon, start, and enable the service:

```bash
sudo systemctl daemon-reload
sudo systemctl start queryx-backend
sudo systemctl enable queryx-backend
```

4. Verify backend status:

```bash
sudo systemctl status queryx-backend
```

You can test the local API endpoint:

```bash
curl http://127.0.0.1:8000/api/health
```

Expected response: `{"status":"ok", ...}`

---

## 💻 Step 7: Build React Frontend for Production

1. Navigate to the `frontend` folder:

```bash
cd /home/ec2-user/QueryX/frontend
```

2. Install npm dependencies:

```bash
npm install
```

3. Create frontend production environment configuration:

```bash
nano .env.production
```

Add the following (leaving `VITE_API_BASE_URL` empty allows Nginx to handle `/api` requests on the same domain via relative routing):

```ini
VITE_API_BASE_URL=
```

4. Build static production assets:

```bash
npm run build
```

This generates optimized static files inside `/home/ec2-user/QueryX/frontend/dist`.

---

## 🌐 Step 8: Configure Nginx Reverse Proxy on Amazon Linux

On Amazon Linux, custom site configurations are placed directly in `/etc/nginx/conf.d/`.

1. Grant directory traverse permissions so Nginx can access files in `/home/ec2-user`:

```bash
chmod 755 /home/ec2-user
chmod 755 /home/ec2-user/QueryX
chmod 755 /home/ec2-user/QueryX/frontend
chmod 755 /home/ec2-user/QueryX/frontend/dist
```

2. Create a new Nginx configuration file:

```bash
sudo nano /etc/nginx/conf.d/queryx.conf
```

3. Add the following configuration (replace `YOUR_DOMAIN_OR_EC2_IP` with your EC2 Public IP or Domain Name):

```nginx
server {
    listen 80;
    server_name YOUR_DOMAIN_OR_EC2_IP;

    # Maximum file upload size for custom SQLite database uploads
    client_max_body_size 50M;

    # Serve React Frontend static build
    root /home/ec2-user/QueryX/frontend/dist;
    index index.html;

    # Handle SPA routing (React Router fallback)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Proxy all backend requests to FastAPI
    location /api/ {
        proxy_pass http://127.0.0.1:8000/api/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }

    # Optional: Direct endpoint proxies
    location /ask {
        proxy_pass http://127.0.0.1:8000/ask;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Security Headers
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options "nosniff";
}
```

4. Test Nginx configuration syntax:

```bash
sudo nginx -t
```

5. Enable and start Nginx service:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

---

## 🔒 Step 9: Setup Free SSL (HTTPS) with Certbot on Amazon Linux (Optional)

If you have assigned a domain name (e.g., `queryx.yourdomain.com`) to your EC2 IP address:

1. Install Certbot on Amazon Linux 2023 via Python virtualenv / pip:

```bash
sudo python3 -m venv /opt/certbot/
sudo /opt/certbot/bin/pip install --upgrade pip
sudo /opt/certbot/bin/pip install certbot certbot-nginx
sudo ln -sf /opt/certbot/bin/certbot /usr/bin/certbot
```

2. Obtain and configure SSL certificate for Nginx:

```bash
sudo certbot --nginx -d yourdomain.com
```

3. Setup automatic certificate renewal timer:

```bash
echo "0 0,12 * * * root /usr/bin/certbot renew --quiet" | sudo tee -a /etc/crontab
```

---

## 🛠️ Step 10: Maintenance, Monitoring & Updating

### 🔍 Viewing Logs

- **Backend FastAPI Logs**:
  ```bash
  sudo journalctl -u queryx-backend -f
  ```

- **Nginx Access Logs**:
  ```bash
  sudo tail -f /var/log/nginx/access.log
  ```

- **Nginx Error Logs**:
  ```bash
  sudo tail -f /var/log/nginx/error.log
  ```

### 🔄 Deploying Updates / Code Changes

When you update your code on GitHub and want to pull changes to EC2:

```bash
cd /home/ec2-user/QueryX

# 1. Pull latest code
git pull origin main

# 2. Update backend dependencies if modified
source venv/bin/activate
pip install -r requirements.txt

# 3. Restart FastAPI backend
sudo systemctl restart queryx-backend

# 4. Rebuild Frontend
cd frontend
npm install
npm run build

# 5. Reload Nginx
sudo systemctl reload nginx
```

---

## ❓ Troubleshooting Common Deployment Issues on Amazon Linux

| Issue | Root Cause | Solution |
| :--- | :--- | :--- |
| **502 Bad Gateway** | FastAPI backend is down or not running on port 8000. | Check backend status: `sudo systemctl status queryx-backend`. View detailed logs: `sudo journalctl -u queryx-backend -n 50`. |
| **403 Forbidden on static files** | Nginx cannot read `/home/ec2-user/QueryX/frontend/dist` due to directory permissions. | Run permissions fix: `chmod 755 /home/ec2-user` and `chmod -R 755 /home/ec2-user/QueryX/frontend/dist`. |
| **Connection Timed Out** | EC2 Security Group is blocking HTTP (80) or HTTPS (443) traffic. | Edit EC2 Instance Security Group inbound rules to allow port 80 and 443 from `0.0.0.0/0`. |
| **LLM API Error (401/403)** | Missing or invalid API key in `.env`. | Verify `.env` file key: `cat /home/ec2-user/QueryX/.env`. Restart backend service after updating `.env`. |
