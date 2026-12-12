# Adminer
adminer 是一个网页端的 SQL 管理工具，支持多种数据库，其主要设计方向是轻量化（前端看起来就有点简陋），

## 安装

使用 docker 安装：

```bash
docker run -d --name adminer -p 8080:8080 adminer
```

在浏览器中访问 `http://loopback:8080` 即可


包管理器安装：

**Debian / Ubuntu**：`
```bash
sudo apt update
sudo apt install -y adminer php php-mysql php-pgsql
sudo systemctl enable --now httpd  # 根据你的Web服务器，可能是apache2或nginx
```

**RHEL / CentOS / Rocky Linux / AlmaLinux**：
```bash
sudo dnf install -y epel-release
sudo dnf install -y adminer php php-mysql php-pgsql
sudo systemctl enable --now httpd
```

**Arch Linux**：
```bash
sudo pacman -S adminer
sudo systemctl enable --now httpd
```

在浏览器中访问 `http://loopback:8080` 即可

![[hikari_Notes/Linux/存储服务/数据库/RDBMS/images/Adminer/image1.png]]

服务器：数据库服务器的地址
数据库：数据库

进入后：

![[hikari_Notes/Linux/存储服务/数据库/RDBMS/images/Adminer/image2.png]]