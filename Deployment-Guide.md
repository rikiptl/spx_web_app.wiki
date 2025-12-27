1) Deployment Guide (Nginx + HTTPS)

Save as: DEPLOYMENT_NGINX_HTTPS.md

Goal

Public site: https://gexgamma.live

Nginx terminates TLS (HTTPS)

Proxies to Uvicorn/FastAPI on 127.0.0.1:8787

Optional: HTTP→HTTPS redirect

Works with /static/index.html, /landscape, /chart, /api/*

A. Prereqs
1) DNS

In your domain registrar / DNS provider:

A record: gexgamma.live → your Vultr public IP

(Optional) A record: www.gexgamma.live → same IP

Wait for DNS propagation.

2) Server packages
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx ufw

B. Run your app safely (recommended: systemd)
1) Create a systemd service

Create: /etc/systemd/system/gex.service

[Unit]
Description=GEX FastAPI (Uvicorn)
After=network.target

[Service]
User=root
WorkingDirectory=/root/ironcondor
Environment=PYTHONUNBUFFERED=1
ExecStart=/root/ironcondor/.venv/bin/python -m uvicorn gex_web:app --app-dir /root/ironcondor --host 127.0.0.1 --port 8787
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target


Enable + start:

sudo systemctl daemon-reload
sudo systemctl enable gex
sudo systemctl restart gex
sudo systemctl status gex --no-pager


Logs:

journalctl -u gex -f


Note: We bind Uvicorn to 127.0.0.1 so only Nginx can reach it.

C. Nginx reverse proxy config (HTTP first)

Create: /etc/nginx/sites-available/gexgamma.live

server {
    listen 80;
    server_name gexgamma.live www.gexgamma.live;

    # Basic hardening headers (safe defaults)
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options SAMEORIGIN always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;

    # Allow larger responses if needed
    client_max_body_size 10m;

    location / {
        proxy_pass http://127.0.0.1:8787;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # If you ever use server-sent events/websockets later:
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}


Enable it:

sudo ln -sf /etc/nginx/sites-available/gexgamma.live /etc/nginx/sites-enabled/gexgamma.live
sudo nginx -t
sudo systemctl reload nginx


Test (should return HTML from your app):

curl -I http://gexgamma.live/ | head

D. Get HTTPS cert (Let’s Encrypt)
sudo certbot --nginx -d gexgamma.live -d www.gexgamma.live


Choose:

Redirect HTTP → HTTPS: Yes

Renewal test:

sudo certbot renew --dry-run

E. Firewall (UFW)

Open only what you need:

sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'   # opens 80/443
sudo ufw enable
sudo ufw status


Don’t open 8787 publicly if Nginx is proxying it. Keep Uvicorn on 127.0.0.1.

F. Common checks
Verify endpoints
curl -I https://gexgamma.live/static/index.html | head
curl -I https://gexgamma.live/landscape | head
curl -I https://gexgamma.live/chart | head
curl -s "https://gexgamma.live/api/expiries?symbol=%24SPX&limit=3" | jq

If you see the “GEX MVP Use /static/index.html…” message on /

That means / is serving the fallback HTML from gex_web.py. Two options:

Keep it (fine), and use /static/index.html for the dashboard (as you do now), OR

Change your app to serve index at / (optional). If you want this later, I can give a minimal safe patch.

G. Backups before updates

From /root/ironcondor:

cp -a gex_web.py gex_web.py.bak.$(date +%F-%H%M%S)
cp -a static/index.html static/index.html.bak.$(date +%F-%H%M%S)
cp -a static/landscape.html static/landscape.html.bak.$(date +%F-%H%M%S)
cp -a static/chart.html static/chart.html.bak.$(date +%F-%H%M%S)


Restart app:

sudo systemctl restart gex

2) Architecture Diagram

Save as: ARCHITECTURE.md

High-level architecture
           ┌──────────────────────────────────────────────┐
           │                 Browser (User)               │
           │  /static/index.html   /landscape   /chart     │
           └───────────────┬──────────────────────────────┘
                           │ HTTPS (443)
                           ▼
           ┌──────────────────────────────────────────────┐
           │                 NGINX (Reverse Proxy)         │
           │  TLS termination + routing + caching headers  │
           └───────────────┬──────────────────────────────┘
                           │ HTTP (localhost only)
                           ▼
           ┌──────────────────────────────────────────────┐
           │          FastAPI / Uvicorn (gex_web.py)       │
           │  - Serves routes: /api/mvp, /api/expiries     │
           │  - Serves UIs: /landscape, /chart, /static/*  │
           │  - Maintains rolling snapshot cache for       │
           │    max-change windows                         │
           └───────────────┬──────────────────────────────┘
                           │
                           ▼
           ┌──────────────────────────────────────────────┐
           │                Data Sources                   │
           │  - Options chain (Schwab/Yahoo mode)          │
           │  - (Optional) Index quotes ($VIX, $SKEW etc.) │
           └──────────────────────────────────────────────┘

Key data flow

UI selects symbol + expiry (+ strike_count)

UI calls /api/mvp?...

Backend fetches chain, computes:

histogram values (OI + Volume proxy)

walls / pivot / expected move

unusual table (near spot)

maxchange windows (rolling)

UI renders bars + overlays + tables

3) “How GEX Works” Explanation Page

Save as: HOW_GEX_WORKS.md

What “GEX” means (plain English)

Gamma Exposure (GEX) is a way of estimating how options positioning may influence dealer hedging behavior as the underlying price moves.

Gamma measures how fast option delta changes when price changes.

Dealers often hedge option exposure by buying/selling the underlying.

When dealers are long gamma, they tend to sell rips and buy dips (stabilizing).

When dealers are short gamma, they tend to buy rips and sell dips (amplifying moves).

This is why traders talk about “long gamma days” (choppy/pin) vs “short gamma days” (trend/vol).

True dealer GEX vs proxy

True dealer GEX usually requires:

option greeks (gamma, delta)

open interest by strike and contract type

assumptions about dealer side (who holds what)

contract multiplier and volatility inputs

Many retail dashboards use a proxy approach:

emphasize where OI is concentrated (walls)

emphasize where volume is flowing

track changes over time (maxchange)

interpret dominance (calls vs puts) near spot

Your app currently focuses on proxy signals:

Net OI proxy (Calls − Puts)

Volume proxy (CallVol − PutVol)

Max change (largest delta shift in X minutes)

Landscape flow detection (zone-based dominance)

This is intentional: it’s fast, explainable, and doesn’t pretend to be “perfect” dealer GEX.

What the dashboard shows
1) Strike histogram bars

Light bars: OI proxy (net positioning by strike)

Dark overlay: Volume proxy (urgency/flow)

Green vs red indicates call-dominant vs put-dominant pressure

2) Levels

Expected Move (EM): implied daily range estimate (upper/lower)

Call Wall: strike with strongest call-side concentration

Put Wall: strike with strongest put-side concentration

Zero Gamma (proxy): approximate pivot where behavior may change (proxy definition)

3) Max Change

“Max change” answers:

Which strike experienced the biggest delta shift in the last X minutes?

This helps catch:

sudden rotations in positioning

fast hedging shifts

large new flows (or unwind)

Max change is most useful when:

it clusters near spot

it flips sign (from positive to negative) quickly

it aligns with volume expansion

Why this matters for intraday SPX

SPX is heavily options-driven

short-dated expiries (0DTE/1DTE) can change the hedging profile quickly

the map of “where hedging pressure sits” can matter as much as price levels

Important note

This system is not a trade signal engine.
It’s a market structure visualization tool—to support your decisions.

4) Pro Version Roadmap

Save as: PRO_ROADMAP.md

Pro v1: Reliability + Speed

 Persistent caching layer (Redis) for snapshots + maxchange history

 Rate-limiting per IP to protect API (Nginx limit_req)

 Background scheduler to pre-warm snapshots (reduces “null windows” early)

 Better expiry handling:

dropdown-only everywhere (API-friendly)

“latest / next” quick buttons

Pro v2: Advanced Analytics

 Unusual volume module (near spot):

Vol/OI ratio rank

buy vs sell pressure heuristic

bullish/bearish bias tag

 “3-dot pressure” layers:

OI pressure

Volume pressure

Maxchange pressure

 Multi-expiry comparison (dropdown chooses one; “compare” view optional)

 Improved walls:

separate call/put walls by OI and by volume

show “top 3 walls” vs only top 1

Pro v3: Chart Integration

 Chart page enhancements:

full-screen TradingView embed (FOREXCOM:SPX500 5m)

overlay level labels around chart area (spot, EM, walls, zero, maxchange)

optional side legend + quick expiry switch

 Local chart fallback (if TradingView limited):

lightweight OHLC fetch from a permitted source (optional)

Pro v4: Alerts + Automation

 Maxchange flip alerts:

sign flip detection

cooldown per strike

Slack webhook message

 Wall break + EM break alerts

 “Regime watch” module (later, guarded logic)

 Trade journal hooks (snapshot logging every N minutes)

Pro v5: AI Assistant (Backburner, Guardrails First)

 “Explain the last X minutes” using only internal metrics

 No predictions, no trade advice (policy + UI disclaimers)

 Audit log of prompts/responses

 Safety filters + red-flag outputs