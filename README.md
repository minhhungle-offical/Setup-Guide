# LM Setup Guide

Hướng dẫn cài đặt và cấu hình **Linux Mint Debian Edition (LMDE)** cho
môi trường lập trình trên máy cá nhân.

> LMDE dựa trên Debian, không phải Ubuntu. Vì vậy, không sử dụng PPA
> dành riêng cho Ubuntu, không thêm repository Ubuntu và không dùng lệnh
> cài đặt package kiểu Ubuntu nếu repository không hỗ trợ Debian.
>
> Hướng dẫn ưu tiên APT, IBus + Unikey, NVM, VS Code repository chính
> thức và Docker Engine repository dành cho Debian.

------------------------------------------------------------------------

## 1. Cập nhật hệ thống

``` bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove -y
```

Kiểm tra phiên bản hệ điều hành:

``` bash
cat /etc/os-release
```

## 2. Cài công cụ lập trình cơ bản

``` bash
sudo apt install -y \
  git \
  curl \
  wget \
  gpg \
  ca-certificates \
  build-essential \
  g++ \
  make \
  python3 \
  python3-pip \
  python3-venv \
  unzip \
  zip \
  jq \
  fonts-firacode \
  zsh \
  gnome-disk-utility \
  gnome-keyring \
  libsecret-1-0 \
  libsecret-1-dev
```

Một số tiện ích có thể không cần thiết với mọi người. Có thể bỏ package
không dùng khỏi danh sách.

## 3. Cài tiếng Việt bằng IBus + Unikey

Không cài Fcitx5. Sử dụng IBus làm input method framework.

``` bash
sudo apt install -y ibus ibus-unikey
```

Đặt IBus làm bộ gõ mặc định:

``` bash
im-config -n ibus
```

Đăng xuất rồi đăng nhập lại, hoặc khởi động lại máy:

``` bash
sudo reboot
```

Sau khi đăng nhập:

1.  Mở **IBus Preferences**.
2.  Vào tab **Input Method**.
3.  Chọn **Add**.
4.  Tìm **Vietnamese → Unikey** rồi thêm vào.
5.  Chọn kiểu gõ Telex và bảng mã Unicode trong cấu hình Unikey nếu các
    tùy chọn này được hiển thị.

Kiểm tra:

``` bash
im-config -m
```

Kết quả mong muốn:

``` text
ibus
```

Nếu không thấy IBus Preferences trong menu, chạy:

``` bash
ibus-setup
```

## 4. Cài Google Chrome

Tải gói DEB chính thức:

``` bash
wget -O /tmp/google-chrome.deb \
  https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb

sudo apt install -y /tmp/google-chrome.deb
```

Mở Chrome từ menu ứng dụng hoặc chạy:

``` bash
google-chrome
```

## 5. Cài Visual Studio Code

Thêm repository chính thức của Microsoft cho Debian:

``` bash
sudo install -d -m 0755 /etc/apt/keyrings

curl -fsSL https://packages.microsoft.com/keys/microsoft.asc \
  | gpg --dearmor \
  | sudo tee /etc/apt/keyrings/packages.microsoft.gpg > /dev/null

sudo chmod a+r /etc/apt/keyrings/packages.microsoft.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" \
  | sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null

sudo apt update
sudo apt install -y code
```

Mở VS Code:

``` bash
code
```

## 6. Cài Node.js bằng NVM

NVM giúp quản lý nhiều phiên bản Node.js mà không cần cài Node.js toàn
hệ thống.

Cài NVM:

``` bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Nạp cấu hình cho shell hiện tại:

``` bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
```

Cài Node.js LTS:

``` bash
nvm install --lts
nvm use --lts
nvm alias default 'lts/*'
```

Kiểm tra:

``` bash
node -v
npm -v
nvm --version
```

Cài pnpm:

``` bash
npm install -g pnpm
```

Nếu dự án cần Yarn, nên dùng Corepack đi kèm các phiên bản Node.js phù
hợp:

``` bash
corepack enable
```

Kiểm tra:

``` bash
pnpm -v
yarn -v
```

Không cần cài `typescript`, `ts-node` và `@types/node` global nếu dự án
đã khai báo các package này trong `package.json`. Nên cài theo từng
project để tránh xung đột phiên bản.

## 7. Cài Git và cấu hình tài khoản

Cài Git (nếu chưa cài ở bước 2):

``` bash
sudo apt install -y git
```

Cấu hình danh tính mặc định:

``` bash
git config --global user.name "Tên của bạn"
git config --global user.email "email@example.com"
git config --global init.defaultBranch main
```

Kiểm tra:

``` bash
git config --global --list
```

### 7.1. Tạo SSH key cho GitHub

Tạo key cho tài khoản cá nhân:

``` bash
ssh-keygen -t ed25519 -C "email@example.com" -f ~/.ssh/id_ed25519
```

Khởi động SSH agent và thêm key:

``` bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Hiển thị public key để thêm vào GitHub:

``` bash
cat ~/.ssh/id_ed25519.pub
```

Kiểm tra kết nối:

``` bash
ssh -T git@github.com
```

### 7.2. Sử dụng nhiều tài khoản GitHub

Tạo key riêng cho tài khoản công việc:

``` bash
ssh-keygen -t ed25519 -C "work@example.com" -f ~/.ssh/id_ed25519_work
```

Thêm key:

``` bash
ssh-add ~/.ssh/id_ed25519_work
```

Tạo hoặc chỉnh sửa file cấu hình:

``` bash
nano ~/.ssh/config
```

Nội dung mẫu:

``` sshconfig
# Personal account
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes

# Work account
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
```

Phân quyền file:

``` bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_ed25519 ~/.ssh/id_ed25519_work
chmod 644 ~/.ssh/id_ed25519.pub ~/.ssh/id_ed25519_work.pub
```

Clone repository bằng tài khoản công việc:

``` bash
git clone git@github-work:organization/repository.git
```

Cấu hình danh tính riêng trong từng repository:

``` bash
cd /path/to/project

git config user.name "Tên công việc"
git config user.email "work@example.com"
```

## 8. Cài Zsh và Oh My Zsh

Cài Zsh:

``` bash
sudo apt install -y zsh
```

Đặt Zsh làm shell mặc định:

``` bash
chsh -s "$(command -v zsh)"
```

Đăng xuất rồi đăng nhập lại để sử dụng shell mới.

Cài Oh My Zsh:

``` bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Nếu dùng NVM với Zsh, kiểm tra file `~/.zshrc` có đoạn sau:

``` bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
```

Nạp lại cấu hình:

``` bash
source ~/.zshrc
```

## 9. Cài MongoDB Community Edition

MongoDB cần repository chính thức tương ứng với phiên bản Debian mà LMDE
đang sử dụng. Không dùng repository `repo.mongodb.org/apt/ubuntu` trên
LMDE.

Kiểm tra Debian base codename:

``` bash
. /etc/os-release
echo "$VERSION_CODENAME"
```

Kiểm tra hướng dẫn cài đặt chính thức và chọn đúng phiên bản MongoDB
cùng Debian release đang được hỗ trợ:

-   https://www.mongodb.com/docs/manual/administration/install-on-linux/
-   https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-debian/

Sau khi thêm đúng repository theo tài liệu MongoDB, cài và khởi động
dịch vụ:

``` bash
sudo apt update
sudo apt install -y mongodb-org
sudo systemctl enable --now mongod
```

Kiểm tra:

``` bash
sudo systemctl status mongod
mongosh --version
```

Nếu APT báo không tìm thấy package hoặc repository không hỗ trợ Debian
codename hiện tại, dừng lại và chọn hướng dẫn MongoDB dành đúng Debian
release; không ép dùng repository Ubuntu.

# 1. Cài công cụ cần thiết
sudo apt update
sudo apt install -y gnupg curl

# 2. Thêm MongoDB GPG key
curl -fsSL https://pgp.mongodb.com/server-8.0.asc | \
sudo gpg --dearmor --yes -o /usr/share/keyrings/mongodb-server-8.0.gpg

# 3. Thêm repository Ubuntu 24.04 Noble
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | \
sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list

# 4. Cài MongoDB
sudo apt update
sudo apt install -y mongodb-org

# 5. Khởi động MongoDB
sudo systemctl enable mongod
sudo systemctl start mongod

# 6. Kiểm tra
sudo systemctl status mongod --no-pager

# 7. Kiểm tra phiên bản
mongod --version
mongosh --version


## 10. Cài PostgreSQL

``` bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable --now postgresql
```

Kiểm tra:

``` bash
sudo systemctl status postgresql
psql --version
```

Chuyển sang tài khoản PostgreSQL:

``` bash
sudo -u postgres psql
```

Thoát PostgreSQL:

``` sql
\q
```

## 11. Cài Docker Engine và Docker Compose

Sử dụng repository Debian chính thức của Docker:

``` bash
sudo apt update

sudo apt install -y ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/debian/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update

sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

Khởi động Docker:

``` bash
sudo systemctl enable --now docker
```

Cho user hiện tại sử dụng Docker không cần `sudo`:

``` bash
sudo usermod -aG docker "$USER"
```

Đăng xuất rồi đăng nhập lại để nhóm mới có hiệu lực. Sau đó kiểm tra:

``` bash
docker run hello-world
docker compose version
```

> Thành viên nhóm `docker` có quyền rất cao trên máy, gần tương đương
> quyền root. Chỉ thêm tài khoản đáng tin cậy vào nhóm này.

## 12. Cài và cấu hình NGINX

``` bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

Kiểm tra:

``` bash
sudo systemctl status nginx
nginx -v
```

Kiểm tra cấu hình:

``` bash
sudo nginx -t
```

Nếu sử dụng UFW và muốn cho phép truy cập web:

``` bash
sudo ufw allow 'Nginx Full'
sudo ufw status
```

Chỉ bật UFW sau khi đã kiểm tra các quy tắc cần thiết để không tự khóa
kết nối quản trị từ xa.

## 13. Cài Yarn (tùy chọn)

Nếu đã bật Corepack ở bước Node.js, ưu tiên quản lý Yarn bằng Corepack:

``` bash
corepack enable
```

Kích hoạt Yarn stable:

``` bash
corepack prepare yarn@stable --activate
```

Kiểm tra:

``` bash
yarn --version
```

Không nên cài đồng thời nhiều bản Yarn từ APT, npm và Corepack nếu không
có nhu cầu cụ thể, vì dễ gây nhầm lẫn executable.

## 14. Công cụ quản lý ổ đĩa

GNOME Disks:

``` bash
sudo apt install -y gnome-disk-utility
```

Mở ứng dụng:

``` bash
gnome-disks
```

## 15. Gỡ ứng dụng không sử dụng (tùy chọn)

Chỉ gỡ những ứng dụng anh chắc chắn không dùng. Ví dụ:

``` bash
sudo apt remove --purge -y thunderbird
sudo apt autoremove --purge -y
```

Nếu muốn gỡ LibreOffice, kiểm tra danh sách package trước:

``` bash
dpkg -l | grep -i libreoffice
```

Sau đó mới gỡ các package phù hợp. Không nên dùng wildcard rộng như
`libreoffice*` khi chưa kiểm tra danh sách package sẽ bị xóa.

## 16. Tắt SSH Server nếu không sử dụng (tùy chọn)

Không cài hoặc bật SSH Server nếu máy chỉ dùng làm máy lập trình cá nhân
và không cần truy cập từ xa.

Kiểm tra trạng thái:

``` bash
systemctl status ssh
```

Nếu SSH Server đã được cài nhưng không sử dụng:

``` bash
sudo systemctl disable --now ssh
```

Nếu muốn gỡ SSH Server:

``` bash
sudo apt remove --purge -y openssh-server
sudo apt autoremove -y
```

Lưu ý: không thực hiện bước này nếu anh đang quản trị máy qua SSH. Việc
dừng SSH có thể làm mất kết nối từ xa.

## 17. Script cài đặt các package cơ bản

Script dưới đây chỉ cài công cụ cơ bản từ repository LMDE/Debian. Các
thành phần cần repository bên ngoài như VS Code, Chrome, MongoDB và
Docker được tách riêng ở các bước trên.

``` bash
#!/usr/bin/env bash
set -e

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
  g++ \
  make \
  python3 \
  python3-pip \
  python3-venv \
  unzip \
  zip \
  jq \
  fonts-firacode \
  zsh \
  ibus \
  ibus-unikey \
  gnome-disk-utility \
  gnome-keyring \
  libsecret-1-0 \
  libsecret-1-dev

echo "[3/3] Cleanup..."
sudo apt autoremove -y

echo "Basic LMDE development environment setup completed."
echo "Next: configure IBus, install VS Code/Chrome, Node.js, database and Docker as needed."
```

Lưu thành `lmde-setup.sh`, sau đó chạy:

``` bash
chmod +x lmde-setup.sh
./lmde-setup.sh
```

------------------------------------------------------------------------

## 18. Kiểm tra môi trường sau khi cài đặt

``` bash
echo "===== OS ====="
cat /etc/os-release

echo "===== Git ====="
git --version

echo "===== Node.js ====="
node -v
npm -v

echo "===== pnpm ====="
pnpm -v

echo "===== Python ====="
python3 --version

echo "===== MongoDB ====="
mongosh --version

echo "===== PostgreSQL ====="
psql --version

echo "===== Docker ====="
docker --version
docker compose version

echo "===== NGINX ====="
nginx -v

echo "===== VS Code ====="
code --version
```
