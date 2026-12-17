# Lab 01: Deploy React + Vite Portfolio on AWS EC2 with Nginx

Deployed [my_portfolio_final](https://github.com/Danish20699/my_portfolio_final) on an Ubuntu EC2 instance in `ap-southeast-2` (Sydney) and served it publicly over HTTP via Nginx.

## Architecture & Setup
- **Instance:** `blog_web_aws` | `Ubuntu Server 26.04 LTS` | `t3.micro` | `8 GiB gp3` EBS
- **Security Group:** Inbound TCP `22` (SSH) + TCP `80` (HTTP)
- **Key Pair:** RSA `.pem` with Windows permissions locked down via `icacls` (Windows equivalent of `chmod 400`)

## Deployment Commands (On EC2)
```bash
sudo apt update && sudo apt install -y nginx git nodejs npm
git clone https://github.com/Danish20699/my_portfolio_final.git
cd my_portfolio_final && npm install && npm run build
sudo rm -rf /var/www/html/*
sudo cp -r dist/* /var/www/html/
sudo systemctl restart nginx
```

## Troubleshooting & Lessons Learned
- **White screen on initial deploy:** Copying the raw repo to `/var/www/html` loaded only the `<title>` tag. Inspecting `/var/log/nginx/access.log` showed `GET /src/main.jsx` — browsers cannot execute unbundled JSX/TypeScript. Building `dist/` via `npm run build` fixed it immediately.
- **HTTP vs HTTPS on raw IP:** Browsers often default to `https://` (`443`), causing `ERR_CONNECTION_REFUSED` when no SSL cert is configured. Accessing via `http://<PUBLIC_IP>` (`80`) loaded the site.
- **Cost cleanup:** Terminated EC2 after verification and confirmed root EBS volume deletion under **EC2 -> Volumes**.

## Screenshots

![Portfolio live on AWS EC2](./screenshots/01-ec2-live.jpg)
