### acme申请证书

```bash
apt install wget curl sudo vim git socat lsof ufw -y
```

```bash
curl https://get.acme.sh | sh
```

```bash
alias acme.sh=~/.acme.sh/acme.sh && acme.sh --upgrade --auto-upgrade
```

```bash
acme.sh --set-default-ca --server letsencrypt
```

```bash
acme.sh --issue -d 你的域名 --standalone --keylength ec-256
```

```bash
acme.sh --install-cert -d 你的域名 --ecc \--fullchain-file /etc/fullchain.cer \--key-file /etc/private.key
```

```bash
chown -R nobody:nogroup /etc
```

- 备份已申请的SSL证书路径：

  /etc/fullchain.cer

  /etc/private.key

