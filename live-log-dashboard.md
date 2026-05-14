# Live Log Dashboard — Implementation Guide

A real-time server log dashboard for `fitcall.me` that streams logs from the EC2 server to a browser-based UI — no SSH required. Two separate dashboards: one for staging, one for production.

---

## Architecture Overview

```
EC2 Server (Ubuntu)
│
├── /var/log/personal-trainer/
│   ├── backend-staging.log
│   ├── backend-staging-error.log
│   ├── backend-production.log
│   └── backend-production-error.log
│
├── Node.js log server (port 5000, internal only)
│   ├── Tails log files
│   └── Streams lines via WebSocket
│
└── nginx (TLS termination + reverse proxy)
    ├── logs.staging.fitcall.me → /staging dashboard
    └── logs.fitcall.me         → /production dashboard
```

**How it works:** The Node.js server watches log files in real time using `tail`. When a new line is written, it is pushed over a WebSocket connection to anyone with the dashboard open in their browser. nginx proxies the HTTP and WebSocket traffic and adds password protection.

---

## Prerequisites

- Ubuntu EC2 instance (as per `DEPLOYMENT.md`)
- Node.js 20 already installed on the server
- nginx already configured for `fitcall.me`
- DNS records for `logs.fitcall.me` and `logs.staging.fitcall.me` pointing to the server IP
- SSL certificates for both subdomains (via Certbot/Let's Encrypt)

---

## Step 1 — Create the Log Directory

The log directory should already exist from the main deployment setup. Verify it:

```bash
ls /var/log/personal-trainer/
```

If it doesn't exist, create it:

```bash
sudo mkdir -p /var/log/personal-trainer
sudo chown -R deploybot:deploybot /var/log/personal-trainer
```

---

## Step 2 — Create the Dashboard Directory

```bash
sudo mkdir -p /var/www/personal-trainer/log-dashboard/public
sudo chown -R deploybot:deploybot /var/www/personal-trainer/log-dashboard
```

---

## Step 3 — Install Node.js Dependencies

```bash
cd /var/www/personal-trainer/log-dashboard
npm init -y
npm install express ws tail
```

---

## Step 4 — Create the Log Server

Create `/var/www/personal-trainer/log-dashboard/server.js`:

```javascript
const express = require('express');
const { WebSocketServer } = require('ws');
const { Tail } = require('tail');
const http = require('http');
const path = require('path');

const app = express();
const server = http.createServer(app);

const ENVIRONMENTS = {
  staging: [
    '/var/log/personal-trainer/backend-staging.log',
    '/var/log/personal-trainer/backend-staging-error.log',
  ],
  production: [
    '/var/log/personal-trainer/backend-production.log',
    '/var/log/personal-trainer/backend-production-error.log',
  ],
};

// Serve staging dashboard at /staging
app.get('/staging', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'dashboard.html'));
});

// Serve production dashboard at /production
app.get('/production', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'dashboard.html'));
});

// WebSocket handler — detects which env from query param
// ws://logs.fitcall.me/ws?env=staging
// ws://logs.fitcall.me/ws?env=production
const wss = new WebSocketServer({ server, path: '/ws' });

wss.on('connection', (ws, req) => {
  const params = new URL(req.url, 'http://localhost').searchParams;
  const env = params.get('env');

  if (!ENVIRONMENTS[env]) {
    ws.close(1008, 'Invalid environment');
    return;
  }

  console.log(`Client connected to ${env} dashboard`);

  const tails = ENVIRONMENTS[env].map((filePath) => {
    const tail = new Tail(filePath, { flushAtEOF: true });

    tail.on('line', (line) => {
      if (ws.readyState === ws.OPEN) {
        ws.send(JSON.stringify({
          source: filePath.includes('error') ? 'error' : 'info',
          timestamp: new Date().toISOString(),
          message: line,
          env,
        }));
      }
    });

    tail.on('error', (err) => console.error(`Tail error on ${filePath}:`, err));
    return tail;
  });

  ws.on('close', () => tails.forEach(t => t.unwatch()));
});

server.listen(5000, '127.0.0.1', () => {
  console.log('Log dashboard running on port 5000');
});
```

---

## Step 5 — Create the Frontend Dashboard

Create `/var/www/personal-trainer/log-dashboard/public/dashboard.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>fitcall.me Logs</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { background: #0d1117; color: #e6edf3; font-family: monospace; padding: 24px; }
    header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }
    h1 { font-size: 18px; }
    h1 span.staging    { color: #d29922; }
    h1 span.production { color: #f85149; }
    #status { font-size: 12px; color: #6e7681; }
    #status.connected { color: #3fb950; }
    #filters { margin-bottom: 12px; display: flex; gap: 8px; }
    #filters button {
      padding: 4px 14px; cursor: pointer; border-radius: 4px;
      border: 1px solid #30363d; background: #161b22; color: #e6edf3; font-size: 12px;
    }
    #filters button.active { background: #58a6ff; color: #000; border-color: #58a6ff; }
    #log-count { font-size: 12px; color: #6e7681; margin-bottom: 8px; }
    #logs {
      height: 78vh; overflow-y: auto; border: 1px solid #30363d;
      padding: 12px; border-radius: 6px; display: flex; flex-direction: column-reverse;
    }
    .log-entry { padding: 4px 0; border-bottom: 1px solid #21262d; font-size: 12px; line-height: 1.5; }
    .source    { color: #58a6ff; margin-right: 6px; }
    .timestamp { color: #6e7681; margin-right: 6px; }
    .error { color: #f85149; }
    .info  { color: #e6edf3; }
  </style>
</head>
<body>
  <header>
    <h1>fitcall.me — <span id="env-label"></span> Logs</h1>
    <div id="status">Connecting...</div>
  </header>
  <div id="filters">
    <button class="active" data-filter="all">All</button>
    <button data-filter="error">Errors Only</button>
    <button data-filter="info">Info Only</button>
  </div>
  <div id="log-count">0 entries</div>
  <div id="logs"></div>

  <script>
    // Detect env from URL path: /staging or /production
    const env = location.pathname.replace('/', '') || 'staging';
    const envLabel = document.getElementById('env-label');
    envLabel.textContent = env.toUpperCase();
    envLabel.className = env;
    document.title = `fitcall.me — ${env.toUpperCase()} Logs`;

    let currentFilter = 'all';
    let entryCount = 0;
    const logsDiv = document.getElementById('logs');
    const statusEl = document.getElementById('status');
    const countEl = document.getElementById('log-count');

    const ws = new WebSocket(`wss://${location.host}/ws?env=${env}`);

    ws.onopen = () => {
      statusEl.textContent = '● Live';
      statusEl.className = 'connected';
    };

    ws.onclose = () => {
      statusEl.textContent = '○ Disconnected';
      statusEl.className = '';
    };

    ws.onmessage = (event) => {
      const { source, timestamp, message } = JSON.parse(event.data);
      if (currentFilter !== 'all' && source !== currentFilter) return;

      entryCount++;
      countEl.textContent = `${entryCount} entries`;

      const entry = document.createElement('div');
      entry.className = 'log-entry';
      entry.dataset.source = source;
      entry.innerHTML = `
        <span class="source">[${source.toUpperCase()}]</span>
        <span class="timestamp">${timestamp}</span>
        <span class="${source}">${escapeHtml(message)}</span>`;
      logsDiv.prepend(entry);

      // Keep max 300 entries
      while (logsDiv.children.length > 300) logsDiv.removeChild(logsDiv.lastChild);
    };

    function escapeHtml(str) {
      return str.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
    }

    document.querySelectorAll('#filters button').forEach(btn => {
      btn.addEventListener('click', (event) => {
        currentFilter = btn.dataset.filter;
        document.querySelectorAll('#filters button').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        document.querySelectorAll('.log-entry').forEach(entry => {
          entry.style.display =
            currentFilter === 'all' || entry.dataset.source === currentFilter
              ? '' : 'none';
        });
      });
    });
  </script>
</body>
</html>
```

---

## Step 6 — Create a systemd Service

Create `/etc/systemd/system/personal-trainer-log-dashboard.service`:

```ini
[Unit]
Description=Personal Trainer Log Dashboard
After=network.target

[Service]
Type=simple
User=deploybot
WorkingDirectory=/var/www/personal-trainer/log-dashboard
ExecStart=/usr/bin/node server.js
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable personal-trainer-log-dashboard
sudo systemctl start personal-trainer-log-dashboard
sudo systemctl status personal-trainer-log-dashboard --no-pager
```

---

## Step 7 — Issue SSL Certificates

If you haven't already issued certificates for the log subdomains:

```bash
sudo certbot --nginx -d logs.fitcall.me -d logs.staging.fitcall.me
```

---

## Step 8 — Set Up Password Protection

Install `apache2-utils` and create the password file:

```bash
sudo apt install apache2-utils
sudo htpasswd -c /etc/nginx/.htpasswd yourUsername
```

You will be prompted to set a password. Anyone accessing either dashboard will need these credentials.

---

## Step 9 — Configure nginx

Create two nginx site configs.

**Staging dashboard** — `/etc/nginx/sites-available/logs-staging`:

```nginx
server {
    listen 443 ssl;
    server_name logs.staging.fitcall.me;

    ssl_certificate     /etc/letsencrypt/live/logs.staging.fitcall.me/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/logs.staging.fitcall.me/privkey.pem;

    auth_basic "Staging Logs";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        proxy_pass http://127.0.0.1:5000/staging;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }

    location /ws {
        proxy_pass http://127.0.0.1:5000/ws;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

server {
    listen 80;
    server_name logs.staging.fitcall.me;
    return 301 https://$host$request_uri;
}
```

**Production dashboard** — `/etc/nginx/sites-available/logs-production`:

```nginx
server {
    listen 443 ssl;
    server_name logs.fitcall.me;

    ssl_certificate     /etc/letsencrypt/live/logs.fitcall.me/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/logs.fitcall.me/privkey.pem;

    auth_basic "Production Logs";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        proxy_pass http://127.0.0.1:5000/production;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }

    location /ws {
        proxy_pass http://127.0.0.1:5000/ws;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

server {
    listen 80;
    server_name logs.fitcall.me;
    return 301 https://$host$request_uri;
}
```

Enable both configs and reload nginx:

```bash
sudo ln -s /etc/nginx/sites-available/logs-staging /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/logs-production /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## Step 10 — Verify Everything Works

**Check the log dashboard service is running:**

```bash
sudo systemctl status personal-trainer-log-dashboard --no-pager
```

**Check it is listening on port 5000:**

```bash
sudo ss -tlnp | grep 5000
```

**Tail the service logs if something is wrong:**

```bash
sudo journalctl -u personal-trainer-log-dashboard -f
```

**Open the dashboards in a browser:**

| Dashboard | URL |
|-----------|-----|
| Staging | `https://logs.staging.fitcall.me` |
| Production | `https://logs.fitcall.me` |

Enter the credentials you set in Step 8. You should see the live log stream as soon as the backend generates activity.

---

## File Structure Summary

```
/var/www/personal-trainer/log-dashboard/
├── server.js           # Node.js WebSocket log server
├── package.json
├── node_modules/
└── public/
    └── dashboard.html  # Browser dashboard UI

/etc/systemd/system/
└── personal-trainer-log-dashboard.service

/etc/nginx/sites-available/
├── logs-staging
└── logs-production

/etc/nginx/.htpasswd    # Dashboard credentials
```

---

## Adding a Team Member

To give a new team member access, add them to the htpasswd file:

```bash
sudo htpasswd /etc/nginx/.htpasswd newUsername
```

No service restart needed — nginx reads the file on each request.

---

## Troubleshooting

**Dashboard loads but shows no logs**

The log files may not exist yet if the backend hasn't run. Generate some activity or check:

```bash
ls -la /var/log/personal-trainer/
```

**WebSocket disconnects immediately**

Check nginx is correctly proxying the `Upgrade` header and that the `location /ws` block exists in both site configs.

**Service fails to start**

Check that `deploybot` has read access to the log files:

```bash
sudo -u deploybot cat /var/log/personal-trainer/backend-staging.log
```

If permission denied:

```bash
sudo chown deploybot:deploybot /var/log/personal-trainer/*.log
```

**Port 5000 already in use**

```bash
sudo ss -tlnp | grep 5000
sudo kill <PID>
sudo systemctl restart personal-trainer-log-dashboard
```
