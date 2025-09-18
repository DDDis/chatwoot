## Chatwoot 本地开发环境搭建指南（Windows WSL2 + Ubuntu 22.04）

本指南从 0 开始，帮助你在 Windows 上通过 WSL2 搭建 Chatwoot 开发环境，并成功访问 http://localhost:3000。

- **Ruby**: 3.4.4（`Gemfile` 固定）
- **Node**: 23.x
- **pnpm**: 10.x
- **PostgreSQL**: 14/15/16（需安装 `pgvector` 扩展）
- **Redis**: ≥ 7.0
- 后端：Rails/Puma（3000），前端：Vite（3036）

---

## 目录
- 安装 WSL2 与 Ubuntu
- 系统依赖
- 安装 Ruby 3.4.4（rbenv）
- 安装 Node 23 与 pnpm 10
- PostgreSQL + pgvector
- Redis 7
- 拉取项目与依赖安装
- 环境变量
- 初始化数据库
- 启动开发环境
- 默认账号
- 常见问题速解
- Docker Compose（可选）
- WSL 常用命令

---

## 安装 WSL2 与 Ubuntu

在 PowerShell（管理员）中：
```powershell
wsl --install -d Ubuntu-22.04
wsl -l -v
```

进入 Ubuntu：
```powershell
wsl -d Ubuntu-22.04
```

可选启用 systemd（更稳）：
```bash
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[boot]
systemd=true
EOF
```
然后在 PowerShell 执行：
```powershell
wsl --shutdown
```

Windows 盘路径映射：E:\ 对应 `/mnt/e`。

---

## 系统依赖
```bash
sudo apt update
sudo apt install -y build-essential git curl gnupg pkg-config \
  libssl-dev zlib1g-dev libreadline-dev libyaml-dev libxml2-dev libxslt1-dev \
  libcurl4-openssl-dev libffi-dev libpq-dev imagemagick libvips dos2unix
```

---

## 安装 Ruby 3.4.4（rbenv）
```bash
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init - bash)"' >> ~/.bashrc
source ~/.bashrc
git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build

rbenv install 3.4.4
rbenv global 3.4.4
ruby -v
gem install bundler
```

网络受限时，可把安装脚本源换成 jsDelivr：
```bash
curl -fsSL https://fastly.jsdelivr.net/gh/rbenv/ruby-build@master/install.sh | bash
```

---

## 安装 Node 23 与 pnpm 10

优先使用 nvm：
```bash
curl -fsSL https://fastly.jsdelivr.net/gh/nvm-sh/nvm@v0.40.1/install.sh -o /tmp/install_nvm.sh
bash /tmp/install_nvm.sh
source ~/.bashrc

nvm install 23
nvm use 23
node -v

corepack enable
corepack prepare pnpm@10.2.0 --activate
pnpm -v

# 国内加速（可选）
pnpm config set registry https://registry.npmmirror.com
```

无法安装 nvm 时，直接用二进制包：
```bash
NODE_VER=v23.9.0
ARCH=node-${NODE_VER}-linux-x64
curl -fSL https://npmmirror.com/mirrors/node/${NODE_VER}/${ARCH}.tar.xz -o /tmp/node.tar.xz
sudo mkdir -p /usr/local/lib/nodejs
sudo tar -xJf /tmp/node.tar.xz -C /usr/local/lib/nodejs
echo 'export PATH=/usr/local/lib/nodejs/'${ARCH}'/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

---

## PostgreSQL + pgvector

安装 PostgreSQL 并添加 PGDG 源以安装 `pgvector`：
```bash
sudo install -d /usr/share/keyrings
curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | \
  gpg --dearmor | sudo tee /usr/share/keyrings/postgresql.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/postgresql.gpg] http://apt.postgresql.org/pub/repos/apt jammy-pgdg main" | \
  sudo tee /etc/apt/sources.list.d/pgdg.list >/dev/null

sudo apt update
sudo apt install -y postgresql postgresql-contrib postgresql-14-pgvector  # 若是 PG15/16，改成 15/16
sudo service postgresql restart
```

初始化数据库：
```bash
sudo -u postgres psql -c "CREATE ROLE chatwoot WITH LOGIN PASSWORD '你的密码' SUPERUSER;"
sudo -u postgres createdb -O chatwoot chatwoot_dev
sudo -u postgres createdb -O chatwoot chatwoot_test
psql -h 127.0.0.1 -U chatwoot -d chatwoot_dev -c "CREATE EXTENSION IF NOT EXISTS vector;"
```

---

## Redis 7

Ubuntu 22.04 自带的可能是 6.0.16，建议升到 7.x：
```bash
sudo apt update
sudo apt install -y build-essential tcl curl
VER=7.2.5
curl -fsSL https://download.redis.io/releases/redis-${VER}.tar.gz -o /tmp/redis.tar.gz
cd /tmp && tar xzf redis.tar.gz && cd redis-${VER}
make -j"$(nproc)"
sudo make install         # 安装到 /usr/local/bin

sudo service redis-server stop || true
pkill -f redis-server || true
sudo /usr/local/bin/redis-server --daemonize yes

redis-cli ping
redis-cli INFO server | grep redis_version
```

（或使用 Docker `redis:7-alpine`。）

---

## 拉取项目与依赖安装

进入项目：
```bash
cd /mnt/e/GoWorkplace/chatwoot
```

Bundler & RubyGems 镜像：
```bash
gem install bundler:2.5.16
bundle _2.5.16_ config set --global mirror.https://rubygems.org https://gems.ruby-china.com
```

Git 依赖镜像（解决 GitHub 拉取慢）：
```bash
git config --global url."https://gitclone.com/github.com/".insteadOf https://github.com/
```

安装 Ruby 依赖：
```bash
bundle _2.5.16_ install --jobs=4 --retry=3
```

安装前端依赖：
```bash
pnpm install
pnpm add -D sass
```

Windows 检出导致脚本 CRLF 时：
```bash
dos2unix bin/*
chmod +x bin/rails bin/rake bin/bundle bin/vite
```

---

## 环境变量（`.env`）
```bash
cat > .env << 'EOF'
RAILS_ENV=development
NODE_ENV=development

POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DATABASE=chatwoot_dev
POSTGRES_USERNAME=chatwoot
POSTGRES_PASSWORD=你的密码

REDIS_URL=redis://127.0.0.1:6379/0

DISABLE_MINI_PROFILER=1
ENABLE_ACCOUNT_SIGNUP=true
EOF
```

---

## 初始化数据库
```bash
sudo service postgresql start
bundle exec rails db:chatwoot_prepare
```

提示 `fiddle` 的 warning 可忽略。

---

## 启动开发环境

- 方式 A（推荐，Rails + Vite 一起跑）
```bash
pnpm run start:dev
# Rails: http://localhost:3000
# Vite:  http://localhost:3036/vite-dev/
```

- 方式 B（隧道模式，稳定绕过代理）
```bash
DISABLE_MINI_PROFILER=1 foreman start -f Procfile.tunnel
# 访问 http://localhost:3000
```

---

## 默认账号（开发环境）
- **Email**: `john@acme.inc`
- **Password**: `Password1!`

自建管理员：
```bash
bundle exec rails c
User.create!(email: 'admin@example.com', password: 'Password1!', confirmed_at: Time.current, type: 'SuperAdmin')
```

---

## 常见问题速解

- **Fetching rubygems 卡住**：
  - `gem install bundler:2.5.16`
  - `bundle config mirror.https://rubygems.org https://gems.ruby-china.com`

- **Git 依赖下载失败（gnutls/超时）**：
  - `git config --global url."https://gitclone.com/github.com/".insteadOf https://github.com/`
  - 清缓存后重试：删除 `~/.rbenv/versions/3.4.4/lib/ruby/gems/3.4.0/cache/bundler/git/*`

- **缺少 pgvector**：
  - 安装 `postgresql-XX-pgvector` 并 `sudo service postgresql restart`

- **Redis 版本过低，Sidekiq 退出**：
  - 升级至 7.x（源码或 Docker）

- **/vite-dev/ 500 或空白页**：
  - `pnpm add -D sass`，必要时移除 `sass-embedded`
  - `.env` 中 `DISABLE_MINI_PROFILER=1`
  - 或使用 `Procfile.tunnel`

- **bin/rails 提示 \r**：
  - `dos2unix bin/* && chmod +x bin/rails bin/vite`

- **查看日志**：
  - `tail -f log/development.log`

---

## Docker Compose（可选）

项目根已提供 `docker-compose.yaml`。最小 `.env`：
```bash
cat > .env << 'EOF'
RAILS_ENV=development
NODE_ENV=development
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DATABASE=chatwoot
POSTGRES_USERNAME=postgres
POSTGRES_PASSWORD=
REDIS_PASSWORD=chatwoot
REDIS_URL=redis://:chatwoot@redis:6379/0
DISABLE_MINI_PROFILER=1
VITE_DEV_SERVER_HOST=vite
EOF
```

启动：
```bash
docker compose up -d --build
# 访问 http://localhost:3000
```

---

## WSL 常用命令（PowerShell）

```powershell
wsl -l -v           # 查看发行版
wsl -d Ubuntu-22.04 # 进入指定发行版
wsl --cd .          # 从当前目录进入对应 Linux 路径
wsl --shutdown      # 停止所有发行版
```

---
