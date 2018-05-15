# Cowboy Install

## set up AWS

create VPC, instance, ELB

## install code

```
# SSH into machine
ssh...

# clone repo
git clone https://github.com/kinfoundation/payment-service.git /opt/payment-service

# install make
apt install -y make git jq

# install pip3, pipenv
apt install python3-pip
pip3 install -U pip pipenv awscli

# install deps
make install-prod

# get config
aws --region=us-east-1 ssm get-parameters --names prod-payment --with-decryption | jq '.Parameters[] | select(.Name == "prod-payment")| .Value' | sed -e 's/^"//' -e 's/"$//' > /opt/payment-service/secrets/.secrets
```

## install nginx

`apt update && apt install -y nginx`

paste the following to `/etc/nginx/sites-enabled/default`
```
server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    server_name payment-service.kinmarketplace.com;

    resolver 8.8.8.8 8.8.4.4 valid=180s;

    location /status {
         return 200;
    }

    location /index.html {
        return 444;
    }

    location / {
        proxy_pass http://localhost:3000;

        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
        proxy_buffering off;
        proxy_redirect off;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host $host:$server_port;
        proxy_set_header X-Forwarded-Server $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

paste the following into `/etc/systemd/system/payment.service`:
```
[Unit]
Description=Run payment-service
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/opt/payment-service/
ExecStart=/usr/bin/make run-prod

[Install]
WantedBy=multi-user.target
```

paste the following into `/etc/systemd/system/payment-worker.service`:
```
[Unit]
Description=Run payment-worker
After=network.target

[Service]
User=ubuntu
Group=www-data
WorkingDirectory=/opt/payment-service/
ExecStart=/usr/bin/make worker-prod

[Install]
WantedBy=multi-user.target
```

give permissions to systemd
```
chown ubuntu:www-data /opt/payment-service -R
```

start the service
```
systemctl start payment.service
```

## Test your work

* view logs with `journalctl -u payment.service`
* check endpoint `curl localhost/wallets/GDONWDNLSSK2YRMVQ45BL3ERBO66ZHVQETJF2IVYIQRDOBEKCW7AKZFG`