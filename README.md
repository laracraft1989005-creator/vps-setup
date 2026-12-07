# vps-setup

Ubuntu 新服务器一键初始化脚本（支持 `ubuntu` 用户与免密 sudo、SSH 公钥加固、Docker、Go、NVM/Node.js、Miniconda、Nginx + Certbot）。

## 公共下载链接

```bash
curl -fsSL https://raw.githubusercontent.com/laracraft1989005-creator/vps-setup/main/setup.sh -o setup.sh && chmod +x setup.sh
```

或使用 `wget`：

```bash
wget -qO setup.sh https://raw.githubusercontent.com/laracraft1989005-creator/vps-setup/main/setup.sh && chmod +x setup.sh
```

## 常用示例

```bash
# 配置 SSH 公钥 + 安装 Node.js 22 (NVM)
bash setup.sh --ssh-pubkey "ssh-ed25519 AAAA..." --install-nvm 22

# 安装 Docker + Go + Node LTS
bash setup.sh --install-docker --install-go --install-nvm

# 国内机器加速源
bash setup.sh --use-aliyun --install-docker --install-nvm 22

# 配置域名 Nginx + Let's Encrypt HTTPS
bash setup.sh --domain example.com
```
