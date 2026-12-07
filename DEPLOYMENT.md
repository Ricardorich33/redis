# Redis 单机部署手册

> [!WARNING]
> **免责声明：** 本文档是非官方技术示例，不构成对生产可用性、安全性、合规性或数据完整性的保证。部署、备份、恢复、升级、回滚和故障处理可能造成服务中断或数据丢失。实施前必须根据实际环境完成风险评估、测试和审批，并由操作者自行承担相关责任。完整说明见 [DISCLAIMER.md](DISCLAIMER.md)。

本文档用于在一台 Linux 主机上通过 Docker Compose 部署 Redis，适用于开发、测试及可接受单节点故障的中小型生产场景。

## 1. 部署边界

本项目默认提供以下能力：

- 单节点 Redis 7.4，容器重启后自动恢复
- RDB + AOF 双重持久化
- 密码认证和容器健康检查
- Docker 持久化数据卷
- 数据备份、恢复、升级和回滚流程

本项目不提供自动故障切换或分片。如果业务要求高可用，应另外部署 Redis Sentinel；如果数据量或吞吐超过单机能力，应使用 Redis Cluster。两种架构都需要独立设计和演练。

## 2. 部署前检查

### 2.1 环境要求

- 64 位 Linux 服务器
- Docker Engine 24 或更高版本
- Docker Compose v2
- 至少 2 核 CPU、4 GiB 内存
- `/var/lib/docker` 所在磁盘有足够空间
- 服务器时间已通过 NTP 或 chrony 同步

检查版本：

```bash
docker version
docker compose version
```

检查磁盘和内存：

```bash
df -h
free -h
```

### 2.2 容量规划

示例将 Redis 的 `maxmemory` 设置为 `1gb`，容器限制为 `2g`。生产环境应按实际数据集和峰值连接数调整：

- `maxmemory` 应小于容器内存上限，为 AOF 重写、RDB fork、网络缓冲和客户端缓冲预留空间。
- 数据卷所在磁盘建议至少容纳数据集的 3 到 5 倍。
- RDB 后台保存会触发进程 fork，容器内存上限需要覆盖写入高峰。
- 不能只根据当前数据量选择规格，还要结合 TTL 分布、写入速率和重写频率评估。

### 2.3 网络要求

- Redis 端口只允许业务服务器、监控系统和运维跳板机访问。
- 不得将 `6379` 直接暴露到公网。
- 跨主机访问时使用私有网络、VPN 或 Redis TLS。
- 示例 Compose 文件不映射宿主机端口，应用容器应加入 `redis-internal` 网络。
- 本仓库为公开仓库，不得在示例配置、Issue、提交记录或部署文档中写入真实密钥和生产数据。

## 3. 首次部署

### 3.1 获取配置

在服务器上拉取仓库后进入部署目录：

```bash
git clone https://github.com/Ricardorich33/redis.git
cd redis/deploy
```

仓库中与部署相关的文件：

```text
deploy/
├── compose.yaml
├── redis.conf
└── .env.example
```

### 3.2 设置密码

复制环境变量模板：

```bash
cp .env.example .env
chmod 600 .env
```

生成随机密码并写入 `.env`：

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

将 `.env` 中的 `REDIS_PASSWORD` 替换为生成结果。不要把真实 `.env` 提交到 Git，也不要在命令历史、聊天记录或工单中记录密码。

生产环境建议通过云密钥管理服务、Vault、Kubernetes Secret 或其他密钥系统注入密码，而不是长期保存明文 `.env`。

`.env.example` 只包含占位值。仓库根目录的 `.gitignore` 已忽略 `deploy/.env`，但这不能替代提交前检查和密钥扫描。

### 3.3 固定镜像版本

`compose.yaml` 默认使用 `${REDIS_IMAGE:-redis:7.4-alpine}`。正式上线时应在测试环境验证后，将镜像固定到明确版本，最好固定到镜像 digest：

```yaml
image: redis@sha256:具体镜像摘要
```

不要在生产环境直接依赖可变的 `latest` 标签。

### 3.4 检查并启动

检查 Compose 配置：

```bash
docker compose config
```

启动 Redis：

```bash
docker compose up -d
```

查看状态和日志：

```bash
docker compose ps
docker compose logs --tail=100 redis
```

容器状态应为 `running (healthy)`。日志中不应出现持久化失败、权限错误或认证配置错误。

## 4. 部署后验证

### 4.1 连通性和认证

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" ping'
```

预期输出：

```text
PONG
```

验证错误密码会被拒绝：

```bash
docker compose exec redis redis-cli --no-auth-warning -a wrong-password ping
```

预期返回 `AUTH failed` 或认证相关错误。不要在正式日志中长期保留该测试命令的输出。

### 4.2 读写测试

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" set deployment:check ok'

docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" get deployment:check'
```

第二条命令应输出 `ok`。验证完成后删除测试键：

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" del deployment:check'
```

### 4.3 持久化状态

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" info persistence'
```

重点确认：

- `loading:0`
- `rdb_last_bgsave_status:ok`
- `aof_last_bgrewrite_status:ok`
- `aof_last_write_status:ok`

### 4.4 重启恢复测试

首次上线前必须执行一次：

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" set restore:check ok'

docker compose restart redis

docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" get restore:check'
```

预期仍返回 `ok`。测试后删除该键：

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" del restore:check'
```

## 5. 配置说明

`deploy/redis.conf` 的关键配置如下：

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `maxmemory` | `1gb` | Redis 数据内存上限，需按实际容量调整 |
| `maxmemory-policy` | `noeviction` | 达到上限后拒绝写入，避免静默淘汰业务数据 |
| `appendonly` | `yes` | 开启 AOF，降低故障时的数据丢失窗口 |
| `appendfsync` | `everysec` | 通常最多丢失约 1 秒写入数据 |
| `save` | 900/300/60 秒规则 | 定期生成 RDB 快照 |
| `maxclients` | `10000` | 最大客户端连接数 |

`noeviction` 适用于不能接受键被静默删除的场景。缓存型业务可评估 `allkeys-lru` 等策略，但必须先明确缓存可丢失范围。

若业务不能接受最多约 1 秒的数据丢失，可将 `appendfsync` 调整为 `always`，但会明显增加写延迟并降低吞吐，需要压测后决定。

修改配置后执行：

```bash
docker compose up -d --force-recreate
docker compose ps
```

重启前先确认当前持久化状态正常。不要在有写入高峰时执行重启。

## 6. 网络和访问控制

### 6.1 容器网络

示例服务只加入内部 Docker 网络，没有宿主机端口映射。其他 Compose 服务可加入相同网络后通过服务名访问：

```yaml
services:
  app:
    networks:
      - redis-internal

networks:
  redis-internal:
    external: true
    name: redis_redis-internal
```

实际网络名称可通过以下命令确认：

```bash
docker network ls
```

应用连接地址示例：

```text
redis://:<password>@redis:6379/0
```

密码应通过应用的密钥配置注入，不要硬编码到应用代码或镜像。

### 6.2 主机防火墙

如果必须通过宿主机端口访问，先添加 Compose `ports` 映射，再通过防火墙仅放行业务网段。例如：

```yaml
ports:
  - "10.0.0.10:6379:6379"
```

同时限制来源地址：

```bash
sudo ufw allow from 10.0.0.0/24 to any port 6379 proto tcp
sudo ufw status numbered
```

使用其他防火墙时，按相同原则只允许明确的来源网段，禁止 `0.0.0.0/0`。

### 6.3 ACL

示例使用 `requirepass` 提供基础认证。多应用共用 Redis 的生产环境建议启用 ACL，为不同应用分配不同用户和键空间：

```text
ACL SETUSER app on >替换为强密码 ~app:* &* +@read +@write -@dangerous
ACL SETUSER ops on >替换为另一个强密码 ~* &* +@all
ACL SETUSER default off
ACL SAVE
```

`ACL SAVE` 只有在配置了 `aclfile` 时才会持久化。直接在运行时执行 `ACL SETUSER` 而不配置 ACL 文件，重启后会丢失。正式使用前应把 ACL 文件挂载进容器并纳入权限和备份管理。

## 7. 数据备份

### 7.1 备份原则

- 上线前完成备份，并至少每季度执行一次恢复演练。
- 备份文件必须在另一台主机或对象存储中保留副本。
- 备份目录和对象存储应启用访问控制、服务端加密和版本控制。
- 备份失败、磁盘空间不足和持久化状态异常都必须告警。
- 仅创建备份而从未恢复过，不能算可用备份。

推荐的备份频率取决于可接受的数据丢失范围。一般业务可采用每日全量备份，并根据写入重要性增加更短周期的快照。

### 7.2 创建 RDB 备份

以下命令在 `deploy` 目录执行：

```bash
mkdir -p backups
stamp=$(date +%Y%m%d-%H%M%S)

docker compose exec -T redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" bgsave'

docker compose exec -T redis sh -c '
  until [ "$(redis-cli --no-auth-warning -a "$REDIS_PASSWORD" info persistence \
    | tr -d "\r" | sed -n "s/^rdb_bgsave_in_progress://p")" = "0" ]; do
    sleep 1
  done
'

docker compose cp redis:/data/dump.rdb "./backups/redis-${stamp}.rdb"
sha256sum "./backups/redis-${stamp}.rdb" | tee "./backups/redis-${stamp}.sha256"
```

确认备份成功：

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" info persistence'
```

结果中应有 `rdb_last_bgsave_status:ok`。备份完成后将文件同步到独立的备份存储，并按保留策略清理旧文件。清理命令必须限定在专门的备份目录内，执行前先列出待删除文件。

### 7.3 恢复备份

恢复操作会替换当前数据，必须在维护窗口内执行，并确保备份文件来自可信位置。

1. 停止 Redis：

```bash
docker compose stop redis
```

2. 先把当前数据卷完整复制为安全副本：

```bash
docker run --rm \
  -v redis-data:/data \
  -v "$PWD/backups:/backup" \
  alpine:3.20 \
  sh -c 'tar -czf "/backup/pre-restore-$(date +%Y%m%d-%H%M%S).tar.gz" -C /data .'
```

3. 临时关闭 AOF，避免 Redis 启动时优先加载旧 AOF。编辑 `deploy/redis.conf`：

```text
appendonly no
```

4. 将备份 RDB 写入数据卷：

```bash
docker run --rm \
  -v redis-data:/data \
  -v "$PWD/backups:/backup:ro" \
  alpine:3.20 \
  sh -c 'cp /backup/redis-YYYYMMDD-HHMMSS.rdb /data/dump.rdb && chown 999:999 /data/dump.rdb'
```

把示例文件名替换为实际备份文件。不要使用未确认来源或校验失败的文件。

5. 启动并验证数据：

```bash
docker compose up -d redis
docker compose ps
docker compose logs --tail=100 redis
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" info keyspace'
```

6. 业务抽样核验通过后，重新开启 AOF：

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" config set appendonly yes'
```

确认 `aof_rewrite_in_progress:0` 且 AOF 状态为 `ok`：

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" info persistence'
```

然后在 `deploy/redis.conf` 中将 `appendonly` 设回 `yes`。下一次维护窗口重启 Redis，确认 AOF 和 RDB 均正常加载。

## 8. 升级与回滚

### 8.1 升级流程

1. 阅读目标 Redis 版本的发布说明，确认配置项、客户端兼容性和持久化格式变化。
2. 在预发布环境使用同样的数据量级和客户端完成测试。
3. 创建并异地保存升级前备份。
4. 记录当前镜像版本和 digest。
5. 选择低峰维护窗口，暂停非必要写入。
6. 修改 `REDIS_IMAGE` 或 `compose.yaml` 中的固定镜像版本。
7. 拉取镜像并重建容器。

```bash
docker compose pull redis
docker compose up -d --no-deps redis
docker compose ps
docker compose logs --tail=200 redis
```

8. 执行连通性、读写、持久化和业务抽样验证。
9. 观察内存、延迟、连接数、持久化状态和错误日志至少一个完整业务周期。

### 8.2 回滚

将镜像版本改回升级前版本并重建容器：

```bash
docker compose up -d --no-deps --force-recreate redis
```

Redis 新版本写入的数据和持久化文件不一定能被旧版本安全读取。发生跨版本格式变化时，直接降级镜像可能失败或损坏数据。此类回滚必须同时恢复升级前备份，并在隔离环境验证后再操作生产环境。

不要把删除数据卷当作常规排障手段。`docker compose down -v` 会删除该 Compose 项目的命名数据卷，导致 Redis 数据丢失，除非已确认数据无需保留。

## 9. 监控与告警

### 9.1 基础检查

定期采集以下指标：

- `used_memory`、`used_memory_rss`、`maxmemory`
- `mem_fragmentation_ratio`
- `connected_clients`、`maxclients`、`rejected_connections`
- `instantaneous_ops_per_sec`
- `keyspace_hits`、`keyspace_misses`
- `rdb_last_bgsave_status`
- `aof_last_write_status`、`aof_last_bgrewrite_status`
- `latest_fork_usec`
- 数据卷、备份目录和宿主机磁盘剩余空间

执行：

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" info all'
```

查看慢查询：

```bash
docker compose exec redis sh -c \
  'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" slowlog get 20'
```

### 9.2 建议告警

- 容器不健康或重复重启
- 内存使用率持续超过 80%
- 出现 OOM、拒绝连接或大量 `NOAUTH` 错误
- RDB 保存或 AOF 重写失败
- 磁盘空间低于 20%
- 主从延迟（使用 Sentinel 或复制架构时）
- 命令延迟超过业务阈值
- 备份任务失败或超过计划时间未生成新备份

生产环境可部署 `redis_exporter` 对接 Prometheus，并分别为 Redis、容器和宿主机配置告警规则。

## 10. 常见故障排查

### 10.1 `NOAUTH Authentication required`

客户端没有发送认证信息或使用了错误密码。检查连接 URL、环境变量和密钥注入路径，不要在日志中直接打印完整连接串。

### 10.2 `OOM command not allowed`

Redis 已达到 `maxmemory`，且策略为 `noeviction`。应先检查大键、内存增长和 TTL 分布，再决定扩容或调整策略，不要直接盲目开放淘汰。

### 10.3 `MISCONF Redis is configured to save RDB snapshots`

通常表示后台保存失败。检查磁盘空间、目录权限、持久化日志和宿主机资源。修复前不要简单关闭 `stop-writes-on-bgsave-error`。

### 10.4 容器无法启动或数据目录权限错误

检查数据卷权限、镜像用户 UID、磁盘空间和配置语法。先查看日志：

```bash
docker compose logs --tail=200 redis
docker compose config
```

必要时在临时容器中检查文件和权限：

```bash
docker run --rm -v redis-data:/data alpine:3.20 ls -lan /data
```

### 10.5 `ERR max number of clients reached`

检查连接池配置、客户端泄漏和 `maxclients`。修复泄漏优先，提升上限只是临时缓解。还要同步检查容器文件描述符限制和宿主内存。

## 11. 上线检查清单

- [ ] 镜像版本或 digest 已固定并经过测试
- [ ] `.env` 权限为 `600`，真实密码未进入 Git
- [ ] `6379` 未直接暴露到公网
- [ ] 防火墙仅放行明确来源
- [ ] `maxmemory`、容器内存上限和磁盘容量已按峰值评估
- [ ] RDB、AOF 状态正常
- [ ] 重启恢复测试通过
- [ ] 备份已成功生成、校验并复制到独立存储
- [ ] 恢复流程已在非生产环境演练
- [ ] 监控、告警和日志保留已配置
- [ ] 升级与回滚负责人及维护窗口已确认
- [ ] 已明确单节点故障的业务影响和恢复目标

