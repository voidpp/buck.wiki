## Requirements

* python v3.9
* virtualenv (optional, but recommended)

### Create virtualenv (optional)
* `sudo pip install virtualenv`
* pick some folder for the virtualenv's files (eg /var/www/buck)
* `virtualenv /var/www/buck`
* `source /var/www/buck/bin/activate`

### Install system requirements 
* postgresql (and create user, db, etc..)
* redis

### Install claude
* `pip install buck`
* example config:
```yaml
database: postgresql+asyncpg://user:pass@host/name
redis: redis://localhost:6379/1
logger:
  disable_existing_loggers: false
  formatters:
    standard:
      format: '%(asctime)s - %(levelname)s - %(filename)s:%(lineno)s: %(message)s'
  handlers:
    console:
      class: logging.StreamHandler
      formatter: standard
      level: DEBUG
  loggers:
    buck:
      handlers: [console]
      level: DEBUG
      propagate: true
  version: 1
```
* test the install: `uvicorn buck.app:app --host 0.0.0.0 --port 9000`


### Systemd service for web
* make writable `/var/www/buck/` by the www-data user (`chown www-data /var/www/buck/`)
* create systemd service file `/etc/systemd/system/buck.service` with this content:
```systemd
[Unit]
Description=Buck web service
After=network.target
StartLimitIntervalSec=0
[Service]
Type=simple
Restart=always
RestartSec=1
User=www-data
ExecStart=/var/www/buck/bin/uvicorn buck.app:app --workers 4 --host 0.0.0.0 --port 9000

[Install]
WantedBy=multi-user.target
```
