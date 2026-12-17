## 配置免费 HTTPS 证书（Let's Encrypt）

#### Centos / Aliyun Linux

```properties
yum install -y certbot python3-certbot-nginx
```

#### Ubuntu / Debian

安装 Certbot 并获取证书

安装 snapd（如果没有）：

```properties
sudo apt install snapd -y
sudo snap install core;
sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

安装 nginx 插件：

```properties
sudo apt install python3-certbot-nginx -y
```

### 使用 Certbot 自动获取并配置证书

```properties
sudo certbot --nginx -d vpn.mrchi.cn

# 验证
sudo certbot renew --dry-run

```

## 配置证书自动续期

每天凌晨 3 点自动续期

```properties
0 3 * * * certbot renew --quiet --post-hook "systemctl reload nginx" >> /data/wwwlogs/nginx/certbot-renew.log 2>&1

# 创建日志目录
mkdir -p /data/wwwlogs/nginx/
```

说明

- certbot ： Let's Encrypt 的证书管理工具
- renew ：尝试续期系统中所有由 Certbot 管理的证书（如果离过期小于 30 天）
- --quiet ：静默模式，只输出错误和警告，不打印成功信息（适合定时任务）
- --post-hook "systemctl reload nginx" ：如果成功续期了证书，就执行这条命令：`systemctl reload nginx`
- `>> /data/wwwlogs/nginx/certbot-renew.log`：追加标准输出日志
- `2>&1`：把标准错误重定向到标准输出，也写入同一个日志文件