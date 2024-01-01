# Config

## NGINX

### /etc/nginx/conf.d/bird.alexmorson.com.conf
```
server {
    listen 80;
    server_name bird.alexmorson.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    ssl_certificate /etc/letsencrypt/live/alexmorson.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/alexmorson.com/privkey.pem; # managed by Certbot

    server_name bird.alexmorson.com;

    location / {
        proxy_pass http://unix:/srv/bird.alexmorson.com/bird.sock;
    }
}
```

## Systemd

### /etc/systemd/system/bird-site.service
```
[Unit]
Description=Gunicorn instance to serve bird-site
After=network-online.target
Wants=network-online.target

[Service]
User=alexmorson0
Group=www-data
WorkingDirectory=/srv/bird.alexmorson.com/
Environment=PATH=/srv/bird.alexmorson.com/venv/bin/
ExecStart=/srv/bird.alexmorson.com/venv/bin/gunicorn --workers 3 --bind unix:bird.sock -m 007 bird.wsgi:app
Restart=always

[Install]
WantedBy=multi-user.target
```

### /etc/systemd/system/bird-leaderboards.timer
```
[Unit]
Description=Regularly update the leaderboards database

[Timer]
OnCalendar=*:0/10

[Install]
WantedBy=multi-user.target
```

### /etc/systemd/system/bird-leaderboards.service
```
[Unit]
Description=Update the leaderboards database
After=network-online.target
Wants=network-online.target

[Service]
User=alexmorson0
Type=oneshot
Restart=on-failure
RestartSec=10
WorkingDirectory=/srv/bird.alexmorson.com/
Environment=PRIVATE_KEY=<private key>
ExecStart=/srv/bird.alexmorson.com/venv/bin/python -m bird.leaderboards update
```

# Setup

### Files
```
git clone https://github.com/AlexMorson/bird-site.git /srv/bird.alexmorson.com/
cd /srv/bird.alexmorson.com/
```

### CSS
```
sudo apt install npm
npm install less -g
lessc bird/static/style.less bird/static/style.css
```

### Images
```
./bird/optimise-backgrounds.sh
```

### Python Virtual Environment
```
python3 -m venv venv
source venv/bin/activate
poetry install --no-root
python -m bird.leaderboards init
```

### Certbot
```
sudo certbot certonly --nginx
```

### Systemd
```
sudo systemctl enable --now nginx.service bird-site.service bird-leaderboards.timer
```

# Backup

### Export DB
```
sqlite3 leaderboards.sqlite .dump | xz > "leaderboards_$(date +%F).sql.xz"
```