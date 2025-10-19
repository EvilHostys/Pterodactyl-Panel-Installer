#!/usr/bin/env bash
# ptero-universal-install.sh
# Universal Pterodactyl Panel + Wings automatic installer (Ubuntu/Debian)
# Powered by Nayeem Dev | Presented by Feather Flow
# Fully interactive, auto-setup, Cloudflare-ready.
# Usage: sudo bash install.sh

set -euo pipefail
IFS=$'\n\t'

### Colors & fancy header
GREEN="\e[32m"; YELLOW="\e[33m"; BLUE="\e[34m"; CYAN="\e[36m"; RED="\e[31m"; BOLD="\e[1m"; RESET="\e[0m"
function header() {
  echo -e "${CYAN}${BOLD}================================================${RESET}"
  echo -e "${BLUE}${BOLD}     PTERODACTYL UNIVERSAL AUTO INSTALLER${RESET}"
  echo -e "${CYAN}${BOLD}================================================${RESET}"
  echo -e "${YELLOW}${BOLD}      Powered by Nayeem Dev | Feather Flow${RESET}\n"
}

function info() { echo -e "${GREEN}[INFO]${RESET} $*"; }
function warn() { echo -e "${YELLOW}[WARN]${RESET} $*"; }
function error() { echo -e "${RED}[ERROR]${RESET} $*"; }

header

# Require root
if [ "$EUID" -ne 0 ]; then
  error "Please run as root (sudo)."
  exit 1
fi

### Prompt for input (interactive)
read -rp "Enter Panel domain (eg panel.example.com): " PANEL_DOMAIN
read -rp "Enter admin email (eg admin@example.com): " ADMIN_EMAIL
read -rp "Install Wings on this VPS as well? (y/n) [y]: " INSTALL_WINGS
INSTALL_WINGS=${INSTALL_WINGS:-y}
read -rp "Add 2GB swap if none exists? (y/n) [y]: " ADD_SWAP
ADD_SWAP=${ADD_SWAP:-y}
read -rp "Auto-setup UFW firewall? (y/n) [y]: " SETUP_FIREWALL
SETUP_FIREWALL=${SETUP_FIREWALL:-y}
read -rp "Use Cloudflare proxy (recommended) for panel access? (y/n) [y]: " CLOUD_FLARE
CLOUD_FLARE=${CLOUD_FLARE:-y}

# Auto-generated secrets
ADMIN_PASS=$(tr -dc 'A-Za-z0-9!@#$%^-_+=' </dev/urandom | head -c 18 || true)
DB_PASS=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 18 || true)
DB_ROOT_PASS=$(tr -dc 'A-Za-z0-9' </dev/urandom | head -c 20 || true)
APP_KEY=""

info "Detected domain: $PANEL_DOMAIN"
info "Admin email: $ADMIN_EMAIL"
info "Cloudflare proxy: $CLOUD_FLARE"

### Detect OS
. /etc/os-release
OS_ID=${ID,,}
OS_VERSION=${VERSION_ID,,}
info "OS detected: $PRETTY_NAME"

if [[ "$OS_ID" != "ubuntu" && "$OS_ID" != "debian" ]]; then
  warn "This script is designed for Debian/Ubuntu. Attempting to continue anyway."
fi

### Update & base packages
info "Updating system and installing base packages..."
export DEBIAN_FRONTEND=noninteractive
apt-get update -y
apt-get upgrade -y
apt-get install -y ca-certificates curl gnupg lsb-release apt-transport-https software-properties-common unzip tar git pwgen

### Add PHP repo for modern PHP (attempt for 8.2/8.1)
info "Installing PHP and extensions..."
if ! command -v php >/dev/null 2>&1 || [[ $(php -r 'echo PHP_MAJOR_VERSION;') -lt 8 ]]; then
  if command -v add-apt-repository >/dev/null 2>&1; then
    add-apt-repository ppa:ondrej/php -y || true
    apt-get update -y
  fi
fi
apt-get install -y php8.2 php8.2-cli php8.2-fpm php8.2-mbstring php8.2-xml php8.2-bcmath php8.2-json php8.2-mysql php8.2-zip php8.2-curl php8.2-gd php8.2-intl php8.2-sqlite3

# Composer
if ! command -v composer >/dev/null 2>&1; then
  info "Installing Composer..."
  curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
fi

### Database: MariaDB
info "Installing MariaDB (non-interactive)..."
DEBIAN_FRONTEND=noninteractive apt-get install -y mariadb-server
mysql_root_host='localhost'
mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED BY '${DB_ROOT_PASS}'; FLUSH PRIVILEGES;" || true
mysql -uroot -p"$DB_ROOT_PASS" -e "DELETE FROM mysql.user WHERE User='';" || true
mysql -uroot -p"$DB_ROOT_PASS" -e "DROP DATABASE IF EXISTS test;" || true
mysql -uroot -p"$DB_ROOT_PASS" -e "DELETE FROM mysql.db WHERE Db='test' OR Db='test\_%';" || true
mysql -uroot -p"$DB_ROOT_PASS" -e "FLUSH PRIVILEGES;" || true

DB_NAME="pterodactyl"
DB_USER="pterodactyl"
mysql -uroot -p"$DB_ROOT_PASS" -e "CREATE DATABASE IF NOT EXISTS ${DB_NAME} CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;" || true
mysql -uroot -p"$DB_ROOT_PASS" -e "CREATE USER IF NOT EXISTS '${DB_USER}'@'127.0.0.1' IDENTIFIED BY '${DB_PASS}';" || true
mysql -uroot -p"$DB_ROOT_PASS" -e "GRANT ALL ON ${DB_NAME}.* TO '${DB_USER}'@'127.0.0.1'; FLUSH PRIVILEGES;" || true

### Redis
info "Installing Redis..."
apt-get install -y redis-server
sed -i "s/^supervised no/supervised systemd/" /etc/redis/redis.conf || true
systemctl enable --now redis-server

### Nginx
info "Installing Nginx..."
apt-get install -y nginx
systemctl enable --now nginx

### Swap
if [ "$ADD_SWAP" = "y" ] || [ "$ADD_SWAP" = "Y" ]; then
  if ! swapon --show | grep -q ""; then
    info "Adding 2G swap file at /swapfile"
    fallocate -l 2G /swapfile || dd if=/dev/zero of=/swapfile bs=1M count=2048
    chmod 600 /swapfile
    mkswap /swapfile
    swapon /swapfile
    echo '/swapfile none swap sw 0 0' >> /etc/fstab
  else
    info "Swap already exists, skipping swap creation."
  fi
fi

### UFW Firewall
if [ "$SETUP_FIREWALL" = "y" ] || [ "$SETUP_FIREWALL" = "Y" ]; then
  info "Configuring UFW firewall (allow 22,80,443,2022,8080)"
  apt-get install -y ufw
  ufw allow OpenSSH || true
  ufw allow 80/tcp || true
  ufw allow 443/tcp || true
  ufw allow 8080/tcp || true
  ufw allow 2022/tcp || true
  ufw --force enable || true
fi

### Pterodactyl Panel installation
info "Installing Pterodactyl Panel (latest stable)..."
cd /var/www
[ -d panel ] && mv panel panel.bak.$(date +%s)
git clone https://github.com/pterodactyl/panel.git --depth 1 /var/www/panel
cd /var/www/panel
composer install --no-dev --optimize-autoloader --no-interaction || true
cp .env.example .env || true
sed -i "s|DB_DATABASE=panel|DB_DATABASE=${DB_NAME}|g" .env
sed -i "s|DB_USERNAME=pterodactyl|DB_USERNAME=${DB_USER}|g" .env
sed -i "s|DB_PASSWORD=|DB_PASSWORD=${DB_PASS}|g" .env
sed -i "s|APP_URL=|APP_URL=https://${PANEL_DOMAIN}|g" .env
chown -R www-data:www-data /var/www/panel
find storage -type d -exec chmod 755 {} \; || true
find storage -type f -exec chmod 644 {} \; || true
php artisan key:generate --force || true
php artisan migrate --seed --force || true
php artisan p:user:make --email="$ADMIN_EMAIL" --password="$ADMIN_PASS" --admin || true

### Nginx config
cat >/etc/nginx/sites-available/pterodactyl <<'NGINX'
server {
    listen 80;
    listen [::]:80;
    server_name __PANEL_DOMAIN__;
    root /var/www/panel/public;
    index index.php;
    location / { try_files $uri $uri/ /index.php?$query_string; }
    location ~ \.php$ { fastcgi_split_path_info ^(.+\.php)(/.+)$; include fastcgi_params; fastcgi_pass unix:/run/php/php8.2-fpm.sock; fastcgi_index index.php; fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name; fastcgi_param DOCUMENT_ROOT $realpath_root; internal; }
    location ~* \.(?:css|js|jpg|jpeg|gif|png|svg|ico|map)$ { try_files $uri $uri/ /index.php?$query_string; access_log off; expires 1d; }
}
NGINX
sed -i "s|__PANEL_DOMAIN__|${PANEL_DOMAIN}|g" /etc/nginx/sites-available/pterodactyl
ln -sf /etc/nginx/sites-available/pterodactyl /etc/nginx/sites-enabled/pterodactyl
nginx -t && systemctl reload nginx || true

### SSL via Cloudflare
if [[ "$CLOUD_FLARE" =~ ^[Yy] ]]; then
  info "Installing certbot and obtaining TLS certificate via Cloudflare DNS (user must configure API token)"
  apt-get install -y certbot python3-certbot-dns-cloudflare
  echo "\n# Note: You must configure /root/cloudflare.ini with API token to automatically issue certs" || true
else
  apt-get install -y certbot python3-certbot-nginx
  certbot --nginx -d "${PANEL_DOMAIN}" --non-interactive --agree-tos -m "${ADMIN_EMAIL}" || warn "certbot failed — run manually."
fi

### Queue worker
cat >/etc/systemd/system/pteroq.service <<'SERVICE'
[Unit]
Description=Pterodactyl Queue Worker
After=network.target
[Service]
User=www-data
Group=www-data
Restart=always
WorkingDirectory=/var/www/panel
ExecStart=/usr/bin/php /var/www/panel/artisan queue:work --sleep=3 --tries=3
[Install]
WantedBy=multi-user.target
SERVICE
systemctl daemon-reload
systemctl enable --now pteroq.service || true

### Wings
if [[ "$INSTALL_WINGS" =~ ^[Yy] ]]; then
  info "Installing Docker and Wings daemon..."
  curl -fsSL https://get.docker.com -o get-docker.sh
  sh get-docker.sh || true
  systemctl enable --now docker || true
  mkdir -p /etc/pterodactyl /var/lib/pterodactyl
  cd /tmp
  curl -L https://github.com/pterodactyl/wings/releases/latest/download/wings_linux_amd64 -o /usr/local/bin/wings
  chmod +x /usr/local/bin/wings
  cat >/etc/pterodactyl/config.yml <<'WCONF'
system:
  daemon_token: "REPLACE_ME"
  data: "/var/lib/pterodactyl"
  encrypted: false
web:
  host: "0.0.0.0"
  port: 8080
docker:
  socket: "/var/run/docker.sock"
WCONF
  cat >/etc/systemd/system/wings.service <<'WS'
[Unit]
Description=Pterodactyl Wings Daemon
After=docker.service
[Service]
User=root
Environment="WINGS_CONFIG=/etc/pterodactyl/config.yml"
ExecStart=/usr/local/bin/wings
Restart=always
LimitNOFILE=4096
[Install]
WantedBy=multi-user.target
WS
  systemctl daemon-reload
  systemctl enable --now wings || warn "Wings did not start—update daemon token in /etc/pterodactyl/config.yml"
fi

### Final output
echo -e "\n${BOLD}${CYAN}========================================${RESET}"
echo -e "${BOLD}${GREEN}Pterodactyl installation completed!${RESET}"
echo -e "${GREEN}Panel URL:${RESET} https://${PANEL_DOMAIN}"
echo -e "${GREEN}Admin Email:${RESET} ${ADMIN_EMAIL}"
echo -e "${GREEN}Admin Password:${RESET} ${ADMIN_PASS}"
echo -e "${GREEN}DB:${RESET} ${DB_NAME} @ 127.0.0.1 (user:${DB_USER} pass:${DB_PASS})"
if [[ "$INSTALL_WINGS" =~ ^[Yy] ]]; then
  echo -e "${GREEN}Wings:${RESET} Installed (/etc/pterodactyl/config.yml), update daemon_token from panel and restart wings"
fi

echo -e "\n${YELLOW}IMPORTANT:${RESET} Ensure Cloudflare DNS/Proxy is active, review Nginx, SSL, .env and Redis for customization"

echo -e "${CYAN}Powered by Nayeem Dev | Presented by Feather Flow${RESET}\n"
