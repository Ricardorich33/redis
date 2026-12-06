# redis

Redis 单机部署项目，使用 Docker Compose 运行，包含持久化、密码认证、健康检查、备份恢复及升级回滚流程。

## 部署

- [单机 Docker Compose 部署手册](DEPLOYMENT.md)

## 快速开始

```bash
cd deploy
cp .env.example .env
chmod 600 .env
# 编辑 .env，替换 REDIS_PASSWORD
docker compose up -d
docker compose ps
docker compose exec redis sh -c 'redis-cli --no-auth-warning -a "$REDIS_PASSWORD" ping'
```

预期最后一条命令输出 `PONG`。

> 默认配置不向宿主机映射 `6379` 端口，业务容器应通过同一私有 Docker 网络访问 Redis。生产环境使用前请完整阅读[部署手册](DEPLOYMENT.md)，并至少替换密码、固定镜像版本、配置备份和监控。

