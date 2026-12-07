# redis

Redis 单机部署项目，使用 Docker Compose 运行，包含持久化、密码认证、健康检查、备份恢复及升级回滚流程。

> [!WARNING]
> **免责声明：** 本仓库是非官方的公开技术示例，与 Redis Ltd. 不存在隶属、授权或背书关系。部署模板和操作说明仅供参考，不构成生产支持、安全审计或数据恢复承诺。使用前应由具备相应资质的人员结合业务环境完成测试、审查和演练。因使用本项目导致的配置错误、安全事件、服务中断、数据丢失或其他直接或间接损失，由使用者自行承担。完整说明见 [DISCLAIMER.md](DISCLAIMER.md)。

## 部署

- [单机 Docker Compose 部署手册](DEPLOYMENT.md)
- [免责声明](DISCLAIMER.md)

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

> [!IMPORTANT]
> 本仓库是公开仓库。请勿提交 `.env`、真实密码、证书、私钥、客户数据或生产环境连接信息。示例中的占位密码只可用于模板展示，不能用于任何实际环境。

