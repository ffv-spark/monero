# Monero区块链集群部署指南

> 版本: 1.0
> 日期: 2025-11-17
> 基于: Monero代码库主分支

---

## 目录

1. [部署准备](#1-部署准备)
2. [单节点部署](#2-单节点部署)
3. [集群部署](#3-集群部署)
4. [私有网络搭建](#4-私有网络搭建)
5. [性能优化](#5-性能优化)
6. [监控和维护](#6-监控和维护)
7. [故障排查](#7-故障排查)
8. [安全加固](#8-安全加固)

---

## 1. 部署准备

### 1.1 系统要求

#### 硬件要求

```
最低配置 (同步节点):
┌────────────────┬─────────────────────────────────┐
│ CPU            │ 2核 2.0GHz+                     │
│ 内存           │ 4GB RAM                         │
│ 存储           │ 200GB SSD (区块链数据~160GB)    │
│ 网络           │ 10 Mbps                         │
└────────────────┴─────────────────────────────────┘

推荐配置 (公共RPC节点):
┌────────────────┬─────────────────────────────────┐
│ CPU            │ 4核+ 3.0GHz                     │
│ 内存           │ 8GB+ RAM                        │
│ 存储           │ 500GB NVMe SSD                  │
│ 网络           │ 100 Mbps+                       │
└────────────────┴─────────────────────────────────┘

挖矿节点 (RandomX):
┌────────────────┬─────────────────────────────────┐
│ CPU            │ AMD Ryzen/EPYC (高L3缓存)       │
│ 内存           │ 4GB+ RAM (3GB用于RandomX)       │
│ 存储           │ 200GB SSD                       │
│ 网络           │ 10 Mbps                         │
└────────────────┴─────────────────────────────────┘
```

#### 软件要求

```bash
# Ubuntu 22.04 LTS (推荐)
# 或 Debian 11+, CentOS 8+, Arch Linux

# 必需依赖
- GCC 7.3+ 或 Clang 7.0+
- CMake 3.5+
- Boost 1.66+
- OpenSSL
- libzmq 4.2.0+
- libunbound 1.4.16+
- libsodium
- libreadline 6.3.0+
- LMDB (内置)
```

### 1.2 源码编译

#### 克隆仓库

```bash
# 克隆Monero仓库
git clone --recursive https://github.com/monero-project/monero.git
cd monero

# 切换到稳定版本 (可选)
git checkout v0.18.3.1
git submodule update --init --recursive
```

#### 安装依赖 (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install -y \
    build-essential cmake pkg-config \
    libboost-all-dev libssl-dev \
    libzmq3-dev libunbound-dev \
    libsodium-dev libunwind8-dev \
    liblzma-dev libreadline-dev \
    libexpat1-dev libgtest-dev \
    doxygen graphviz libhidapi-dev \
    libusb-1.0-0-dev libprotobuf-dev \
    protobuf-compiler libudev-dev
```

#### 编译

```bash
# 创建构建目录
mkdir build && cd build

# 配置 (Release版本)
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DARCH=native \
    -DBUILD_TESTS=OFF

# 编译 (使用所有CPU核心)
make -j$(nproc)

# 可选: 安装到系统
sudo make install

# 或者复制到自定义目录
mkdir -p ~/monero-bin
cp bin/* ~/monero-bin/
```

#### 验证编译

```bash
# 检查版本
./bin/monerod --version
# 输出: Monero 'Fluorine Fermi' (v0.18.3.1-release)

# 运行单元测试
./tests/unit_tests/unit_tests

# 检查依赖
ldd ./bin/monerod | grep "not found"
# 应该没有输出
```

---

## 2. 单节点部署

### 2.1 目录结构

```bash
# 创建目录
sudo mkdir -p /opt/monero/{bin,data,logs}
sudo mkdir -p /etc/monero

# 复制可执行文件
sudo cp build/bin/monerod /opt/monero/bin/
sudo cp build/bin/monero-wallet-cli /opt/monero/bin/
sudo cp build/bin/monero-wallet-rpc /opt/monero/bin/

# 设置权限
sudo useradd -r -s /bin/false monero
sudo chown -R monero:monero /opt/monero
sudo chmod 700 /opt/monero/data
```

### 2.2 配置文件

创建 `/etc/monero/monerod.conf`:

```ini
# Monero守护进程配置

# 数据目录
data-dir=/opt/monero/data

# 日志配置
log-file=/opt/monero/logs/monero.log
log-level=0
max-log-file-size=104857600  # 100MB
max-log-files=10

# P2P网络配置
p2p-bind-ip=0.0.0.0
p2p-bind-port=18080
p2p-external-port=18080

# 连接限制
out-peers=64           # 出站连接
in-peers=64            # 入站连接
limit-rate-up=8192     # 上传限制 KB/s
limit-rate-down=32768  # 下载限制 KB/s

# RPC配置
rpc-bind-ip=127.0.0.1
rpc-bind-port=18081
restricted-rpc=1       # 受限RPC (公共节点使用)
confirm-external-bind=1

# 数据库配置
db-sync-mode=safe:sync:1000blocks
max-concurrency=4

# 性能调优
block-sync-size=20
prep-blocks-threads=4
fast-block-sync=1

# 检查点
enable-dns-blocklist=1

# 带宽优化
fluffy-blocks=1

# 隐私
hide-my-port=0        # 0=广播, 1=隐藏
no-igd=0              # 0=启用UPnP, 1=禁用
```

### 2.3 systemd服务

创建 `/etc/systemd/system/monerod.service`:

```ini
[Unit]
Description=Monero Daemon
After=network.target

[Service]
Type=forking
PIDFile=/run/monero/monerod.pid
User=monero
Group=monero

# 启动命令
ExecStart=/opt/monero/bin/monerod \
    --config-file /etc/monero/monerod.conf \
    --detach \
    --pidfile /run/monero/monerod.pid

# 停止命令
ExecStop=/opt/monero/bin/monerod exit

# 自动重启
Restart=on-failure
RestartSec=30s

# 运行时目录
RuntimeDirectory=monero
RuntimeDirectoryMode=0755

# 安全加固
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=true
ReadWritePaths=/opt/monero/data /opt/monero/logs

# 资源限制
LimitNOFILE=8192
LimitNPROC=512

[Install]
WantedBy=multi-user.target
```

### 2.4 启动节点

```bash
# 重载systemd配置
sudo systemctl daemon-reload

# 启动服务
sudo systemctl start monerod

# 查看状态
sudo systemctl status monerod

# 设置开机自启
sudo systemctl enable monerod

# 查看日志
sudo journalctl -u monerod -f

# 或者查看日志文件
sudo tail -f /opt/monero/logs/monero.log
```

### 2.5 验证同步

```bash
# 检查同步状态
/opt/monero/bin/monerod --rpc-bind-port=18081 status

# 输出示例:
# Height: 2850000/2850000 (100.0%) on mainnet
# Peers: 42 (out:8 in:34)
# Uptime: 5d 12h 34m 56s
# Difficulty: 328493827234
# Hash rate: 2.74 GH/s

# 通过RPC检查
curl -X POST http://127.0.0.1:18081/json_rpc \
  -d '{"jsonrpc":"2.0","id":"0","method":"get_info"}' \
  -H 'Content-Type: application/json'

# 检查对等节点
curl -X POST http://127.0.0.1:18081/json_rpc \
  -d '{"jsonrpc":"2.0","id":"0","method":"get_connections"}' \
  -H 'Content-Type: application/json'
```

---

## 3. 集群部署

### 3.1 集群架构

```
Monero集群架构示例:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

                    ┌─────────────────┐
                    │  负载均衡器      │
                    │  (nginx/HAProxy)│
                    └────────┬────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
      ┌─────▼─────┐    ┌─────▼─────┐    ┌─────▼─────┐
      │ RPC Node1 │    │ RPC Node2 │    │ RPC Node3 │
      │ (受限RPC) │    │ (受限RPC) │    │ (受限RPC) │
      └─────┬─────┘    └─────┬─────┘    └─────┬─────┘
            │                │                │
            └────────────────┼────────────────┘
                             │
                    ┌────────▼────────┐
                    │  全节点集群      │
                    │  (P2P网络)      │
                    └─────────────────┘
                             │
                    ┌────────▼────────┐
                    │  数据库备份节点  │
                    │  (定期备份)     │
                    └─────────────────┘
```

### 3.2 负载均衡配置

#### nginx配置

创建 `/etc/nginx/conf.d/monero-rpc.conf`:

```nginx
upstream monero_rpc {
    least_conn;  # 最少连接负载均衡

    server 192.168.1.101:18081 max_fails=3 fail_timeout=30s weight=1;
    server 192.168.1.102:18081 max_fails=3 fail_timeout=30s weight=1;
    server 192.168.1.103:18081 max_fails=3 fail_timeout=30s weight=1;

    # 健康检查
    keepalive 32;
}

# 速率限制
limit_req_zone $binary_remote_addr zone=rpc_limit:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=addr:10m;

server {
    listen 80;
    server_name rpc.example.com;

    # 重定向到HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name rpc.example.com;

    # SSL配置
    ssl_certificate /etc/letsencrypt/live/rpc.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/rpc.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    # 日志
    access_log /var/log/nginx/monero-rpc-access.log;
    error_log /var/log/nginx/monero-rpc-error.log;

    # 速率限制
    limit_req zone=rpc_limit burst=20 nodelay;
    limit_conn addr 10;

    # 反向代理
    location / {
        proxy_pass http://monero_rpc;
        proxy_http_version 1.1;

        # 头部
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 超时
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 300s;

        # 缓冲
        proxy_buffering on;
        proxy_buffer_size 4k;
        proxy_buffers 8 4k;

        # WebSocket支持 (ZMQ)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    # 健康检查端点
    location /health {
        access_log off;
        return 200 "OK\n";
        add_header Content-Type text/plain;
    }
}
```

#### HAProxy配置

创建 `/etc/haproxy/haproxy.cfg`:

```
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin
    stats timeout 30s
    user haproxy
    group haproxy
    daemon

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5000
    timeout client  300000
    timeout server  300000

# 前端
frontend monero_rpc_front
    bind *:18081
    mode http
    default_backend monero_rpc_back

# 后端
backend monero_rpc_back
    mode http
    balance roundrobin

    # 健康检查
    option httpchk POST /json_rpc HTTP/1.1\r\nContent-Type:\ application/json
    http-check expect status 200

    # 服务器
    server node1 192.168.1.101:18081 check inter 10s fall 3 rise 2
    server node2 192.168.1.102:18081 check inter 10s fall 3 rise 2
    server node3 192.168.1.103:18081 check inter 10s fall 3 rise 2

# 统计页面
listen stats
    bind *:8404
    stats enable
    stats uri /
    stats refresh 10s
    stats admin if TRUE
```

### 3.3 集群节点配置

#### 主节点配置 (node1)

`/etc/monero/monerod.conf`:

```ini
data-dir=/opt/monero/data
log-file=/opt/monero/logs/monero.log
log-level=0

# P2P配置
p2p-bind-ip=0.0.0.0
p2p-bind-port=18080
out-peers=128
in-peers=128

# RPC配置 (仅本地)
rpc-bind-ip=192.168.1.101
rpc-bind-port=18081
restricted-rpc=1
confirm-external-bind=1

# 性能优化
db-sync-mode=safe:async:10000blocks
max-concurrency=8
prep-blocks-threads=8
block-sync-size=50

# 优先节点 (集群内部)
add-priority-node=192.168.1.102:18080
add-priority-node=192.168.1.103:18080
```

#### 备份节点配置

`/etc/monero/monerod-backup.conf`:

```ini
data-dir=/opt/monero/data
log-file=/opt/monero/logs/monero.log

# 禁用RPC (纯同步节点)
no-rpc=1

# P2P配置
p2p-bind-ip=192.168.1.104
p2p-bind-port=18080

# 连接到主节点
add-exclusive-node=192.168.1.101:18080

# 快速同步
fast-block-sync=1
db-sync-mode=safe:async:10000blocks
```

### 3.4 数据同步

#### 使用区块链导出/导入

```bash
# 在主节点导出区块链
/opt/monero/bin/monero-blockchain-export \
    --data-dir /opt/monero/data \
    --output-file /tmp/blockchain.raw

# 压缩
gzip /tmp/blockchain.raw

# 传输到其他节点
rsync -avz --progress /tmp/blockchain.raw.gz node2:/tmp/

# 在其他节点导入
/opt/monero/bin/monero-blockchain-import \
    --data-dir /opt/monero/data \
    --input-file /tmp/blockchain.raw
```

#### 直接复制数据库

```bash
# 在主节点停止服务
sudo systemctl stop monerod

# 创建数据库快照
sudo rsync -av --progress \
    /opt/monero/data/lmdb/ \
    /backup/monero-snapshot-$(date +%Y%m%d)/

# 传输到其他节点
sudo rsync -av --progress \
    /opt/monero/data/lmdb/ \
    node2:/opt/monero/data/lmdb/

# 设置权限
ssh node2 "sudo chown -R monero:monero /opt/monero/data"

# 重启服务
sudo systemctl start monerod
```

---

## 4. 私有网络搭建

### 4.1 修改网络ID

编辑 `src/cryptonote_config.h`:

```cpp
namespace privatenet {
    // 自定义网络ID (防止连接到公共网络)
    boost::uuids::uuid const NETWORK_ID = { {
        0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xFF, 0x00, 0x11,
        0x22, 0x33, 0x44, 0x55, 0x66, 0x77, 0x88, 0x99
    } };

    // 自定义创世交易 (可以使用默认的)
    std::string const GENESIS_TX = config::GENESIS_TX;
    uint32_t const GENESIS_NONCE = 12345;

    // 自定义端口
    uint16_t const P2P_DEFAULT_PORT = 48080;
    uint16_t const RPC_DEFAULT_PORT = 48081;
    uint16_t const ZMQ_RPC_DEFAULT_PORT = 48082;

    // 地址前缀
    uint64_t const CRYPTONOTE_PUBLIC_ADDRESS_BASE58_PREFIX = 42;
}
```

### 4.2 启动私有网络节点

#### 第一个节点 (种子节点)

```bash
./monerod \
    --regtest \
    --data-dir /data/private-node1 \
    --p2p-bind-port 48080 \
    --rpc-bind-port 48081 \
    --rpc-bind-ip 0.0.0.0 \
    --confirm-external-bind \
    --fixed-difficulty 100 \
    --offline \
    --start-mining YOUR_WALLET_ADDRESS \
    --mining-threads 2 \
    --log-level 1
```

#### 第二个节点

```bash
./monerod \
    --regtest \
    --data-dir /data/private-node2 \
    --p2p-bind-port 48090 \
    --rpc-bind-port 48091 \
    --rpc-bind-ip 0.0.0.0 \
    --confirm-external-bind \
    --add-exclusive-node 192.168.1.100:48080 \
    --fixed-difficulty 100 \
    --log-level 1
```

#### 第三个节点

```bash
./monerod \
    --regtest \
    --data-dir /data/private-node3 \
    --p2p-bind-port 48095 \
    --rpc-bind-port 48096 \
    --add-exclusive-node 192.168.1.100:48080 \
    --fixed-difficulty 100
```

### 4.3 私有网络测试

```bash
# 检查连接
curl -X POST http://localhost:48081/json_rpc \
  -d '{"jsonrpc":"2.0","id":"0","method":"get_connections"}' \
  -H 'Content-Type: application/json'

# 检查区块高度
curl -X POST http://localhost:48081/json_rpc \
  -d '{"jsonrpc":"2.0","id":"0","method":"get_block_count"}' \
  -H 'Content-Type: application/json'

# 生成测试钱包
./monero-wallet-cli --testnet \
    --generate-new-wallet test-wallet \
    --password ""

# 发送测试交易
# ... 使用钱包CLI发送交易 ...
```

---

## 5. 性能优化

### 5.1 数据库优化

```ini
# monerod.conf

# 同步模式
# safe - 安全但慢
# fast - 快但有数据丢失风险
# fastest - 最快但仅用于初始同步
db-sync-mode=safe:async:10000blocks

# 并发数 (根据CPU核心数调整)
max-concurrency=8

# 准备区块线程
prep-blocks-threads=8

# 批量同步
block-sync-size=50
```

### 5.2 内存优化

```bash
# 调整系统参数
sudo sysctl -w vm.swappiness=10
sudo sysctl -w vm.vfs_cache_pressure=50

# 永久保存
cat <<EOF | sudo tee -a /etc/sysctl.conf
vm.swappiness=10
vm.vfs_cache_pressure=50
EOF
```

### 5.3 网络优化

```ini
# 增加连接数
out-peers=128
in-peers=128

# 带宽限制
limit-rate-up=20480    # 20 MB/s
limit-rate-down=51200  # 50 MB/s

# Fluffy blocks
fluffy-blocks=1

# 禁用UPnP (服务器环境)
no-igd=1
```

### 5.4 SSD优化

```bash
# 对于NVMe SSD
# 启用TRIM
sudo fstrim -v /opt/monero/data

# 添加到cron (每周执行)
echo "0 2 * * 0 root fstrim -v /opt/monero/data" | \
    sudo tee -a /etc/crontab

# 挂载选项 (在/etc/fstab中)
# /dev/nvme0n1p1 /opt/monero/data ext4 noatime,nodiratime,discard 0 2
```

---

## 6. 监控和维护

### 6.1 监控脚本

创建 `/opt/monero/scripts/health-check.sh`:

```bash
#!/bin/bash

RPC_PORT=18081
LOG_FILE="/var/log/monero-health.log"

# 获取区块高度
HEIGHT=$(curl -s -X POST http://localhost:$RPC_PORT/json_rpc \
  -d '{"jsonrpc":"2.0","id":"0","method":"get_block_count"}' \
  -H 'Content-Type: application/json' | jq -r .result.count)

# 获取连接数
CONNECTIONS=$(curl -s -X POST http://localhost:$RPC_PORT/json_rpc \
  -d '{"jsonrpc":"2.0","id":"0","method":"get_connection_count"}' \
  -H 'Content-Type: application/json' | jq -r .result.count)

# 检查同步状态
INFO=$(curl -s -X POST http://localhost:$RPC_PORT/json_rpc \
  -d '{"jsonrpc":"2.0","id":"0","method":"get_info"}' \
  -H 'Content-Type: application/json')

SYNC_HEIGHT=$(echo $INFO | jq -r .result.height)
TARGET_HEIGHT=$(echo $INFO | jq -r .result.target_height)

# 日志
echo "[$(date)] Height: $HEIGHT | Connections: $CONNECTIONS | Sync: $SYNC_HEIGHT/$TARGET_HEIGHT" >> $LOG_FILE

# 告警
if [ "$CONNECTIONS" -lt 8 ]; then
    echo "WARNING: Low peer count: $CONNECTIONS" | \
        mail -s "Monero Node Alert" admin@example.com
fi

if [ $((TARGET_HEIGHT - SYNC_HEIGHT)) -gt 100 ]; then
    echo "WARNING: Node out of sync by $((TARGET_HEIGHT - SYNC_HEIGHT)) blocks" | \
        mail -s "Monero Node Alert" admin@example.com
fi
```

添加到crontab:

```bash
# 每5分钟检查一次
*/5 * * * * /opt/monero/scripts/health-check.sh
```

### 6.2 Prometheus监控

安装Monero exporter:

```bash
# 下载exporter
git clone https://github.com/cialu/monerod_exporter.git
cd monerod_exporter

# 运行
python3 monerod_exporter.py \
    --rpc-host 127.0.0.1 \
    --rpc-port 18081 \
    --port 9090
```

Prometheus配置:

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'monero'
    static_configs:
      - targets: ['localhost:9090']
```

Grafana仪表板指标:
- 区块高度
- 同步进度
- 对等节点数
- 交易池大小
- 网络流量
- 系统资源 (CPU, 内存, 磁盘)

### 6.3 备份策略

#### 每日增量备份

```bash
#!/bin/bash
# /opt/monero/scripts/backup.sh

BACKUP_DIR="/backup/monero"
DATA_DIR="/opt/monero/data"
DATE=$(date +%Y%m%d)

# 创建备份目录
mkdir -p $BACKUP_DIR/$DATE

# 备份LMDB数据库
rsync -av --link-dest=$BACKUP_DIR/latest \
    $DATA_DIR/lmdb/ \
    $BACKUP_DIR/$DATE/lmdb/

# 更新最新链接
rm -f $BACKUP_DIR/latest
ln -s $BACKUP_DIR/$DATE $BACKUP_DIR/latest

# 保留最近7天的备份
find $BACKUP_DIR -maxdepth 1 -type d -mtime +7 -exec rm -rf {} \;

# 日志
echo "[$(date)] Backup completed: $BACKUP_DIR/$DATE" >> /var/log/monero-backup.log
```

#### 每周完整备份

```bash
#!/bin/bash
# /opt/monero/scripts/full-backup.sh

BACKUP_DIR="/backup/monero-full"
DATE=$(date +%Y%m%d)

# 停止服务
systemctl stop monerod

# 打包
tar -czf $BACKUP_DIR/monero-data-$DATE.tar.gz \
    /opt/monero/data/lmdb \
    /etc/monero/monerod.conf

# 启动服务
systemctl start monerod

# 上传到云存储 (可选)
# aws s3 cp $BACKUP_DIR/monero-data-$DATE.tar.gz s3://my-bucket/

# 清理旧备份
find $BACKUP_DIR -name "monero-data-*.tar.gz" -mtime +30 -delete
```

---

## 7. 故障排查

### 7.1 常见问题

#### 节点无法同步

```bash
# 检查对等节点
./monerod status

# 如果对等节点数为0, 手动添加种子节点
./monerod --add-peer seeds.moneroseeds.se:18080

# 检查防火墙
sudo ufw status
sudo ufw allow 18080/tcp

# 检查DNS
nslookup seeds.moneroseeds.se
```

#### 数据库损坏

```bash
# 停止服务
sudo systemctl stop monerod

# 验证数据库
/opt/monero/bin/monero-blockchain-depth \
    --data-dir /opt/monero/data

# 修复数据库 (使用备份)
rm -rf /opt/monero/data/lmdb
cp -r /backup/monero/latest/lmdb /opt/monero/data/

# 重新同步
sudo systemctl start monerod
```

#### 内存不足

```bash
# 检查内存使用
free -h

# 添加swap
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 永久启用
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 7.2 日志分析

```bash
# 查看错误日志
sudo journalctl -u monerod -p err

# 查看特定时间范围
sudo journalctl -u monerod --since "2025-01-01" --until "2025-01-02"

# 实时跟踪
sudo journalctl -u monerod -f

# 搜索特定错误
sudo grep "ERROR" /opt/monero/logs/monero.log | tail -100
```

### 7.3 性能诊断

```bash
# CPU使用
top -p $(pidof monerod)

# 内存分析
sudo pmap -x $(pidof monerod) | tail -1

# 磁盘I/O
sudo iotop -p $(pidof monerod)

# 网络流量
sudo iftop -f "port 18080"

# 打开文件数
lsof -p $(pidof monerod) | wc -l
```

---

## 8. 安全加固

### 8.1 防火墙配置

```bash
# UFW (Ubuntu)
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp          # SSH
sudo ufw allow 18080/tcp       # P2P
sudo ufw limit 22/tcp          # 限制SSH连接
sudo ufw enable

# 仅允许特定IP访问RPC
sudo ufw allow from 192.168.1.0/24 to any port 18081
```

### 8.2 RPC认证

```ini
# monerod.conf
rpc-login=username:password

# 或使用环境变量
# export MONERO_RPC_LOGIN=username:password
```

### 8.3 SSL/TLS配置

使用nginx反向代理 (见第3.2节) 或:

```bash
# 生成自签名证书
openssl req -x509 -newkey rsa:4096 \
    -keyout /etc/monero/key.pem \
    -out /etc/monero/cert.pem \
    -days 365 -nodes

# monerod配置
# rpc-ssl=enabled
# rpc-ssl-private-key=/etc/monero/key.pem
# rpc-ssl-certificate=/etc/monero/cert.pem
```

### 8.4 系统加固

```bash
# 禁用root登录
sudo sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart sshd

# 自动安全更新
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades

# fail2ban防护
sudo apt install fail2ban
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

---

## 总结

通过本指南,您可以:

1. **单节点部署** - 快速启动Monero全节点
2. **集群部署** - 构建高可用RPC服务
3. **私有网络** - 搭建测试/开发环境
4. **性能优化** - 调优数据库和网络
5. **监控维护** - 确保节点稳定运行
6. **安全加固** - 保护节点免受攻击

**关键要点**:
- 使用SSD存储提升性能
- 配置适当的备份策略
- 监控节点健康状态
- 定期更新软件版本
- 启用防火墙和访问控制

**相关资源**:
- 官方文档: https://www.getmonero.org/resources/user-guides/
- GitHub: https://github.com/monero-project/monero
- 社区支持: https://www.reddit.com/r/monerosupport/

---

**相关文档**:
- [文档1: 项目实现流程和技术栈](./1-Monero项目实现流程和技术栈.md)
- [文档2: 模块详细介绍和交互关系](./2-Monero模块详细介绍和交互关系.md)
- [文档3: 创世区块和共识机制](./3-Monero创世区块和共识机制.md)
