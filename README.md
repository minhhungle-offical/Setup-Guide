# LINUX MINT DEVELOPMENT SETUP

Hướng dẫn cài đặt và cấu hình môi trường lập trình trên **Linux Mint 22.3 Zena**.

- OS: Linux Mint 22.3 Zena
- Base: Ubuntu 24.04 LTS Noble
- Architecture: x86_64 / amd64
- Shell: Zsh + Oh My Zsh
- Vietnamese Input: IBus + Unikey
- Node.js: NVM + Node.js LTS
- Package Manager: pnpm
- IDE: Visual Studio Code
- Database: MongoDB Community 8.0 + PostgreSQL
- Container: Docker Engine + Docker Compose
- Web Server: NGINX
- Process Manager: PM2
- Git: SSH authentication

---

# 1. Kiểm tra hệ điều hành

Kiểm tra thông tin Linux Mint:

```bash
cat /etc/os-release
```

Kiểm tra Ubuntu base:

```bash
. /etc/os-release
echo "Mint: $VERSION_CODENAME"
echo "Ubuntu: $UBUNTU_CODENAME"
```

Kết quả mong muốn:

```text
Mint: zena
Ubuntu: noble
```

Kiểm tra kiến trúc CPU:

```bash
dpkg --print-architecture
uname -m
```

Với ThinkPad T470, thông thường kết quả là:

```text
amd64
x86_64
```

**Lưu ý:** Khi thêm repository bên ngoài, phải sử dụng Ubuntu codename `noble`, không sử dụng `zena` làm codename repository.

# 2. Cập nhật hệ thống

```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
sudo apt autoclean
```

Kiểm tra kernel:

```bash
uname -r
```

Khởi động lại nếu có cập nhật kernel:

```bash
sudo reboot
```

# 3. Cài công cụ lập trình cơ bản

```bash
sudo apt install -y \
  git \
  curl \
  wget \
  gpg \
  ca-certificates \
  apt-transport-https \
  software-properties-common \
  build-essential \
  gcc \
  g++ \
  make \
  pkg-config \
  python3 \
  python3-pip \
  python3-venv \
  python3-dev \
  unzip \
  zip \
  jq \
  tree \
  htop \
  btop \
  ncdu \
  net-tools \
  dnsutils \
  openssh-client \
  fonts-firacode \
  zsh \
  ibus \
  ibus-unikey \
  gnome-disk-utility \
  gnome-keyring \
  libsecret-1-0 \
  libsecret-1-dev
```

Một số tiện ích:

```bash
git --version
curl --version
python3 --version
htop --version
```

# 4. Cài tiếng Việt bằng IBus + Unikey

Không cài Fcitx5.

Cài IBus:

```bash
sudo apt update
sudo apt install -y ibus ibus-unikey
```

Chọn IBus làm input method:

```bash
im-config -n ibus
```

Khởi động lại máy:

```bash
sudo reboot
```

Sau khi đăng nhập:

1. Mở IBus Preferences.
2. Chọn tab Input Method.
3. Chọn Add.
4. Tìm Vietnamese → Unikey.
5. Thêm bộ gõ.
6. Chọn Telex và Unicode nếu có tùy chọn.

Mở cấu hình IBus:

```bash
ibus-setup
```

Kiểm tra:

```bash
im-config -m
```

Kết quả mong muốn:

```text
ibus
```

Kiểm tra IBus:

```bash
ibus version
ibus list-engine | grep -i unikey
```

Nếu bộ gõ không xuất hiện, kiểm tra package:

```bash
dpkg -l | grep -E 'ibus|unikey'
```

# 5. Cài Google Chrome

Tải DEB chính thức:

```bash
wget -O /tmp/google-chrome.deb \
  https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
```

Cài đặt:

```bash
sudo apt install -y /tmp/google-chrome.deb
```

Mở Chrome:

```bash
google-chrome
```

Kiểm tra:

```bash
google-chrome --version
```

# 6. Cài Visual Studio Code

Thêm repository Microsoft:

```bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
  | gpg --dearmor \
  | sudo tee /etc/apt/keyrings/packages.microsoft.gpg > /dev/null

sudo chmod a+r /etc/apt/keyrings/packages.microsoft.gpg
```

Thêm repository:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" \
  | sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null
```

Cài đặt:

```bash
sudo apt update
sudo apt install -y code
```

Kiểm tra:

```bash
code --version
```

Mở VS Code:

```bash
code
```

# 7. Cài Node.js bằng NVM

Không cài Node.js trực tiếp từ APT để tránh xung đột phiên bản giữa các project.

Cài NVM:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Nạp NVM vào shell hiện tại:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
```

Cài Node.js LTS:

```bash
nvm install --lts
nvm use --lts
nvm alias default 'lts/*'
```

Kiểm tra:

```bash
node -v
npm -v
nvm --version
```

## 7.1. Cài pnpm

```bash
npm install -g pnpm
```

Kiểm tra:

```bash
pnpm --version
```

## 7.2. Cài Yarn (tùy chọn)

```bash
corepack enable
corepack prepare yarn@stable --activate
```

Kiểm tra:

```bash
yarn --version
```

Không cần cài TypeScript, ts-node và @types/node global. Nên quản lý các package này theo từng project.

# 8. Cài Git và cấu hình tài khoản

Cài Git:

```bash
sudo apt install -y git
```

Cấu hình danh tính:

```bash
git config --global user.name "Tên của bạn"
git config --global user.email "email@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
```

Kiểm tra:

```bash
git config --global --list
```

## 8.1. Tạo SSH key GitHub cá nhân

```bash
ssh-keygen -t ed25519 \
  -C "email@example.com" \
  -f ~/.ssh/id_ed25519
```

Khởi động SSH agent:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Hiển thị public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Thêm public key vào GitHub:

https://github.com/settings/ssh/new

Kiểm tra:

```bash
ssh -T git@github.com
```

## 8.2. Sử dụng nhiều tài khoản GitHub

Tạo SSH key riêng:

```bash
ssh-keygen -t ed25519 \
  -C "work@example.com" \
  -f ~/.ssh/id_ed25519_work
```

Thêm key:

```bash
ssh-add ~/.ssh/id_ed25519_work
```

Tạo file cấu hình:

```bash
nano ~/.ssh/config
```

Nội dung:

```sshconfig
# Personal GitHub
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes

# Work GitHub
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
```

Phân quyền:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_ed25519 ~/.ssh/id_ed25519_work
chmod 644 ~/.ssh/id_ed25519.pub ~/.ssh/id_ed25519_work.pub
```

Clone repository công việc:

```bash
git clone git@github-work:organization/repository.git
```

Cấu hình Git riêng cho project:

```bash
cd /path/to/project

git config user.name "Tên công việc"
git config user.email "work@example.com"
```

# 9. Cài Zsh và Oh My Zsh

Cài Zsh:

```bash
sudo apt install -y zsh
```

Đặt Zsh làm shell mặc định:

```bash
chsh -s "$(command -v zsh)"
```

Đăng xuất rồi đăng nhập lại.

Cài Oh My Zsh:

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Cấu hình NVM trong Zsh:

```bash
nano ~/.zshrc
```

Thêm cuối file:

```bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion"
```

Nạp lại:

```bash
source ~/.zshrc
```

Kiểm tra:

```bash
echo "$SHELL"
zsh --version
nvm --version
node -v
```

# 10. Cài MongoDB Community Edition 8.0

Linux Mint 22.3 sử dụng Ubuntu Noble 24.04 làm nền tảng. Vì vậy sử dụng repository MongoDB dành cho Ubuntu Noble.

Không dùng repository Debian Trixie của LMDE.

Tài liệu chính thức:

https://www.mongodb.com/docs/v8.0/tutorial/install-mongodb-on-ubuntu/

## 10.1. Cài công cụ cần thiết

```bash
sudo apt update
sudo apt install -y gnupg curl
```

## 10.2. Thêm MongoDB GPG key

```bash
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | \
sudo gpg --dearmor --yes \
-o /usr/share/keyrings/mongodb-server-8.0.gpg
```

## 10.3. Thêm MongoDB repository

```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

## 10.4. Cài MongoDB

```bash
sudo apt update
sudo apt install -y mongodb-org
```

## 10.5. Khởi động MongoDB

```bash
sudo systemctl enable --now mongod
```

Kiểm tra trạng thái:

```bash
sudo systemctl status mongod --no-pager
```

## 10.6. Kiểm tra phiên bản

```bash
mongod --version
mongosh --version
```

## 10.7. Kết nối MongoDB

```bash
mongosh
```

Kiểm tra database:

```javascript
show dbs
```

Tạo database thử nghiệm:

```javascript
use mint_test

db.users.insertOne({
  name: "Linux Mint",
  createdAt: new Date()
})

db.users.find()
```

Xóa database thử nghiệm nếu không cần:

```javascript
db.dropDatabase()
```

Thoát:

```javascript
exit
```

## 10.8. Kiểm tra cấu hình MongoDB

File cấu hình:

```bash
sudo nano /etc/mongod.conf
```

Cấu hình mặc định nên giữ MongoDB chỉ lắng nghe localhost:

```yaml
net:
  port: 27017
  bindIp: 127.0.0.1
```

Không mở MongoDB trực tiếp ra Internet.

Kiểm tra cổng:

```bash
sudo ss -lntp | grep 27017
```

Khởi động lại khi thay đổi cấu hình:

```bash
sudo systemctl restart mongod
```

## 10.9. Các lệnh quản lý MongoDB

```bash
sudo systemctl start mongod
sudo systemctl stop mongod
sudo systemctl restart mongod
sudo systemctl status mongod
```

Xem log:

```bash
sudo journalctl -u mongod -f
```

Đường dẫn dữ liệu mặc định:

```text
/var/lib/mongodb
```

Đường dẫn log:

```text
/var/log/mongodb
```

Không xóa thư mục dữ liệu MongoDB khi chưa backup.

# 11. Cài PostgreSQL

Cài PostgreSQL từ repository Ubuntu:

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
```

Khởi động:

```bash
sudo systemctl enable --now postgresql
```

Kiểm tra:

```bash
sudo systemctl status postgresql --no-pager
psql --version
```

Truy cập PostgreSQL:

```bash
sudo -u postgres psql
```

Thoát:

```sql
\q
```

## 11.1. Tạo database và user (ví dụ)

```bash
sudo -u postgres psql
```

SQL:

```sql
CREATE USER devuser WITH PASSWORD 'CHANGE_THIS_PASSWORD';

CREATE DATABASE devdb OWNER devuser;

\l
\du
```

Thoát:

```sql
\q
```

Kiểm tra kết nối:

```bash
psql -h localhost -U devuser -d devdb
```

# 12. Cài Docker Engine và Docker Compose

Sử dụng repository Docker chính thức dành cho Ubuntu.

Tài liệu:

https://docs.docker.com/engine/install/ubuntu/

## 12.1. Cài dependencies

```bash
sudo apt update

sudo apt install -y ca-certificates curl
```

## 12.2. Thêm Docker GPG key

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

## 12.3. Thêm Docker repository

```bash
sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Cập nhật:

```bash
sudo apt update
```

## 12.4. Cài Docker Engine

```bash
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

## 12.5. Khởi động Docker

```bash
sudo systemctl enable --now docker
```

Kiểm tra:

```bash
sudo systemctl status docker --no-pager
```

## 12.6. Kiểm tra Docker

```bash
sudo docker run hello-world
```

Kiểm tra phiên bản:

```bash
docker --version
docker compose version
```

## 12.7. Chạy Docker không cần sudo (tùy chọn)

```bash
sudo usermod -aG docker "$USER"
```

Đăng xuất và đăng nhập lại.

Kiểm tra:

```bash
docker run hello-world
```

**Cảnh báo:** Thành viên nhóm `docker` có quyền rất cao, gần tương đương root. Chỉ thêm tài khoản đáng tin cậy.

## 12.8. Docker Compose mẫu cho MongoDB

Tạo thư mục:

```bash
mkdir -p ~/docker/mongodb
cd ~/docker/mongodb
```

Tạo `compose.yaml`:

```yaml
services:
  mongodb:
    image: mongo:8.0
    container_name: mongodb-dev
    restart: unless-stopped
    ports:
      - "127.0.0.1:27018:27017"
    volumes:
      - mongodb_data:/data/db

volumes:
  mongodb_data:
```

Khởi động:

```bash
docker compose up -d
```

Kết nối:

```bash
mongosh "mongodb://127.0.0.1:27018"
```

Dừng:

```bash
docker compose down
```

Lưu ý: MongoDB cài trực tiếp bằng APT và MongoDB chạy bằng Docker là hai instance riêng biệt. Không chạy cả hai trên cùng cổng host 27017.

# 13. Cài NGINX

```bash
sudo apt update
sudo apt install -y nginx
```

Khởi động:

```bash
sudo systemctl enable --now nginx
```

Kiểm tra:

```bash
sudo systemctl status nginx --no-pager
nginx -v
```

Kiểm tra cấu hình:

```bash
sudo nginx -t
```

Mở trình duyệt:

```text
http://localhost
```

## 13.1. Các lệnh quản lý NGINX

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl status nginx
```

Kiểm tra cấu hình trước khi reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

# 14. Cài Certbot (HTTPS)

Cài Certbot và plugin NGINX:

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Kiểm tra:

```bash
certbot --version
```

Cấp SSL cho domain:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Kiểm tra gia hạn:

```bash
sudo certbot renew --dry-run
```

Chỉ thực hiện cấp SSL khi domain đã trỏ DNS về máy chủ và cổng cần thiết được mở.

# 15. Cài PM2

PM2 quản lý Node.js applications chạy nền.

Cài đặt:

```bash
npm install -g pm2
```

Kiểm tra:

```bash
pm2 --version
```

Khởi chạy ứng dụng:

```bash
pm2 start server.js --name my-api
```

Xem danh sách:

```bash
pm2 list
```

Xem log:

```bash
pm2 logs
```

Khởi động lại:

```bash
pm2 restart my-api
```

Dừng:

```bash
pm2 stop my-api
```

Xóa:

```bash
pm2 delete my-api
```

## 15.1. Cho PM2 tự khởi động cùng hệ thống

```bash
pm2 startup
```

Chạy chính xác lệnh mà PM2 trả về trong Terminal.

Lưu danh sách process:

```bash
pm2 save
```

# 16. Cài công cụ quản lý ổ đĩa

```bash
sudo apt install -y gnome-disk-utility
```

Mở:

```bash
gnome-disks
```

Kiểm tra ổ đĩa:

```bash
lsblk
```

Kiểm tra dung lượng:

```bash
df -h
```

Kiểm tra thư mục chiếm nhiều dung lượng:

```bash
du -h --max-depth=1 ~ | sort -h
```

# 17. Cấu hình Firewall (UFW)

Kiểm tra UFW:

```bash
sudo ufw status
```

Nếu máy chỉ dùng lập trình local, không nhất thiết phải bật UFW.

Nếu cần mở dịch vụ web:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Nếu cần SSH:

```bash
sudo ufw allow 22/tcp
```

Bật firewall sau khi đã cấu hình các quy tắc:

```bash
sudo ufw enable
```

Kiểm tra:

```bash
sudo ufw status verbose
```

Không mở các cổng MongoDB 27017 hoặc PostgreSQL 5432 ra Internet nếu không có nhu cầu và phương án bảo mật phù hợp.

Lưu ý: Docker có thể tạo quy tắc mạng riêng và các cổng container được publish có thể không tuân theo quy tắc UFW như mong đợi. Không coi UFW là lớp bảo vệ duy nhất cho Docker.

# 18. Cấu hình Git và SSH nâng cao

Kiểm tra SSH agent:

```bash
ssh-add -l
```

Nếu chưa có key trong agent:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Kiểm tra Git:

```bash
git config --global --list
```

Kiểm tra SSH GitHub:

```bash
ssh -T git@github.com
```

# 19. Cập nhật và bảo trì hệ thống

Cập nhật package:

```bash
sudo apt update
sudo apt upgrade -y
```

Dọn package không còn sử dụng:

```bash
sudo apt autoremove -y
sudo apt autoclean
```

Kiểm tra package cần nâng cấp:

```bash
apt list --upgradable
```

Kiểm tra dung lượng:

```bash
df -h
```

Kiểm tra RAM:

```bash
free -h
```

Kiểm tra tiến trình:

```bash
htop
```

# 20. Gỡ ứng dụng không sử dụng (tùy chọn)

Ví dụ gỡ Thunderbird:

```bash
sudo apt remove --purge -y thunderbird
sudo apt autoremove --purge -y
```

Kiểm tra LibreOffice:

```bash
dpkg -l | grep -i libreoffice
```

Chỉ gỡ ứng dụng sau khi kiểm tra danh sách package bị ảnh hưởng.

Không dùng wildcard rộng khi chưa biết các package liên quan.

# 21. Tạo script cài đặt công cụ cơ bản

Script chỉ cài package có sẵn từ repository hệ thống. Không tự thêm repository bên ngoài.

Tạo file:

```bash
nano mint-setup.sh
```

Nội dung:

```bash
#!/usr/bin/env bash

set -euo pipefail

if [[ "$EUID" -eq 0 ]]; then
  echo "Không chạy script này bằng root."
  exit 1
fi

if [[ ! -f /etc/os-release ]]; then
  echo "Không xác định được hệ điều hành."
  exit 1
fi

source /etc/os-release

if [[ "${ID:-}" != "linuxmint" ]]; then
  echo "Script này dành cho Linux Mint."
  exit 1
fi

if [[ "${UBUNTU_CODENAME:-}" != "noble" ]]; then
  echo "Script này được thiết kế cho Linux Mint nền Ubuntu Noble."
  exit 1
fi

echo "===== Linux Mint Development Setup ====="

echo "[1/3] Updating system..."
sudo apt update
sudo apt upgrade -y

echo "[2/3] Installing development tools..."

sudo apt install -y \
  git \
  curl \
  wget \
  gpg \
  ca-certificates \
  build-essential \
  gcc \
  g++ \
  make \
  pkg-config \
  python3 \
  python3-pip \
  python3-venv \
  python3-dev \
  unzip \
  zip \
  jq \
  tree \
  htop \
  btop \
  ncdu \
  net-tools \
  dnsutils \
  openssh-client \
  fonts-firacode \
  zsh \
  ibus \
  ibus-unikey \
  gnome-disk-utility \
  gnome-keyring \
  libsecret-1-0 \
  libsecret-1-dev

echo "[3/3] Cleaning up..."
sudo apt autoremove -y
sudo apt autoclean

echo "========================================"
echo "Basic Linux Mint setup completed."
echo ""
echo "Next steps:"
echo "1. Configure IBus + Unikey."
echo "2. Install Chrome."
echo "3. Install VS Code."
echo "4. Install NVM + Node.js + pnpm."
echo "5. Install MongoDB."
echo "6. Install PostgreSQL."
echo "7. Install Docker."
echo "8. Install NGINX + PM2."
echo "========================================"
```

Cấp quyền:

```bash
chmod +x mint-setup.sh
```

Chạy:

```bash
./mint-setup.sh
```

# 22. Kiểm tra toàn bộ môi trường

Chạy từng lệnh:

```bash
echo "===== OPERATING SYSTEM ====="
cat /etc/os-release

echo "===== KERNEL ====="
uname -r

echo "===== ARCHITECTURE ====="
dpkg --print-architecture

echo "===== GIT ====="
git --version

echo "===== SSH ====="
ssh -V

echo "===== NODE.JS ====="
node -v
npm -v
nvm --version

echo "===== PNPM ====="
pnpm --version

echo "===== PYTHON ====="
python3 --version

echo "===== MONGODB ====="
mongod --version
mongosh --version

echo "===== POSTGRESQL ====="
psql --version

echo "===== DOCKER ====="
docker --version
docker compose version

echo "===== NGINX ====="
nginx -v

echo "===== PM2 ====="
pm2 --version

echo "===== VS CODE ====="
code --version

echo "===== DISK ====="
df -h

echo "===== MEMORY ====="
free -h
```

Kiểm tra service:

```bash
systemctl is-active mongod
systemctl is-active postgresql
systemctl is-active docker
systemctl is-active nginx
```

Các service đã cài và đang chạy sẽ trả về:

```text
active
```

---

# 23. Tài liệu chính thức

| Công cụ | Tài liệu |
|---|---|
| Linux Mint | https://linuxmint.com |
| Ubuntu Noble | https://ubuntu.com |
| MongoDB | https://www.mongodb.com/docs |
| PostgreSQL | https://www.postgresql.org/docs |
| Docker | https://docs.docker.com |
| Node.js | https://nodejs.org |
| NVM | https://github.com/nvm-sh/nvm |
| pnpm | https://pnpm.io |
| Visual Studio Code | https://code.visualstudio.com |
| Git | https://git-scm.com/doc |
| NGINX | https://nginx.org/en/docs |
| PM2 | https://pm2.keymetrics.io |
| Certbot | https://certbot.eff.org |

---

## Nguyên tắc cấu hình

1. Ưu tiên APT khi package có sẵn và phù hợp.
2. Repository bên ngoài phải đúng Ubuntu Noble.
3. Không trộn repository Debian Trixie với Ubuntu Noble.
4. Không sử dụng PPA không rõ nguồn gốc.
5. Node.js quản lý bằng NVM.
6. Không cài TypeScript global nếu project không yêu cầu.
7. MongoDB mặc định chỉ bind localhost.
8. Không mở database trực tiếp ra Internet.
9. Không xóa database khi chưa backup.
10. Docker và MongoDB cài trực tiếp là hai môi trường riêng biệt.

**Mục tiêu:** xây dựng Linux Mint thành môi trường phát triển ổn định cho Node.js, React, Next.js, Express, MongoDB, PostgreSQL, Docker và các dự án backend/frontend.
