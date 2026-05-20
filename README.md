# ===== 机场订阅 =====
proxy-providers:
  Airport1:
    url: "在这里填你的订阅"
    type: http
    interval: 86400
    health-check:
      enable: true
      url: https://www.gstatic.com/generate_204
      interval: 300
    proxy: 直连

# ===== 基础节点 =====
proxies:
  - {name: 直连, type: direct}

# ===== 全局设置 =====
mixed-port: 7890
allow-lan: true
bind-address: "*"
ipv6: false
mode: rule
log-level: warning

profile:
  store-selected: true
  store-fake-ip: true

# ===== TUN（防漏关键）=====
tun:
  enable: true
  stack: mixed
  dns-hijack:
    - any:53
    - tcp://any:53
  auto-route: true
  auto-redirect: true
  auto-detect-interface: true

# ===== DNS（核心防泄漏）=====
dns:
  enable: true
  listen: 0.0.0.0:1053
  ipv6: false
  respect-rules: true

  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16

  default-nameserver:
    - 223.5.5.5
    - 119.29.29.29

  nameserver:
    - https://dns.alidns.com/dns-query
    - https://doh.pub/dns-query

  fallback:
    - https://1.1.1.1/dns-query
    - https://8.8.8.8/dns-query

  fallback-filter:
    geoip: true
    geoip-code: CN

  proxy-server-nameserver:
    - https://1.1.1.1/dns-query
    - https://8.8.8.8/dns-query

  fake-ip-filter:
    - "*.lan"
    - "*.local"

# ===== 策略组 =====
proxy-groups:

  - name: 🚀 默认代理
    type: select
    proxies:
      - 🎵 TikTok
      - 🌍 国外自动
      - ♻️ 自动选择
      - 🌐 全部节点
      - 直连

  - name: 🎵 TikTok
    type: url-test
    include-all: true
    interval: 300
    tolerance: 50
    filter: "(?i)(US|United States|JP|Japan|SG|Singapore)"

  - name: 🌍 国外自动
    type: url-test
    include-all: true
    interval: 300
    tolerance: 50
    filter: "^((?!(直连|China|CN|中国)).)*$"

  - name: ♻️ 自动选择
    type: url-test
    include-all: true
    interval: 300
    tolerance: 50

  - name: 🌐 全部节点
    type: select
    include-all: true

# ===== 规则 =====
rules:

  # --- TikTok 强制走代理（最重要）---
  - DOMAIN-SUFFIX,tiktok.com,🎵 TikTok
  - DOMAIN-SUFFIX,tiktokv.com,🎵 TikTok
  - DOMAIN-SUFFIX,byteoversea.com,🎵 TikTok
  - DOMAIN-SUFFIX,ibyteimg.com,🎵 TikTok
  - DOMAIN-KEYWORD,tiktok,🎵 TikTok

  # --- 防系统泄漏 ---
  - DOMAIN-SUFFIX,googleapis.com,🚀 默认代理
  - DOMAIN-SUFFIX,gstatic.com,🚀 默认代理

  # --- 私有网络 ---
  - IP-CIDR,127.0.0.0/8,直连,no-resolve
  - IP-CIDR,10.0.0.0/8,直连,no-resolve
  - IP-CIDR,172.16.0.0/12,直连,no-resolve
  - IP-CIDR,192.168.0.0/16,直连,no-resolve

  # --- 国内直连 ---
  - GEOIP,CN,直连

  # --- 其他走代理 ---
  - MATCH,🚀 默认代理
