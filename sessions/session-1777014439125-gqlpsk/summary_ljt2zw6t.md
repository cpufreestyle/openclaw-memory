## 任务背景
用户部署 Coze Studio 时 coze-server 持续崩溃重启，无法登录。通过逐步排查定位到是 `.env` 配置文件缺少多个关键环境变量导致。

## 执行过程
1. 分析错误日志发现「Bucket name cannot be empty」和「Access Denied」
2. 用 busybox:1.36 容器下载 mc 客户端直接测试 MinIO，确认 MinIO 服务本身健康
3. 检查源代码 backend/infra/storage/impl/minio/minio.go 找到报错链路
4. 逐一修复缺失变量：MYSQL_DSN → ES_ADDR → COZE_MQ_TYPE/MQ_NAME_SERVER
5. 添加 `depends_on: coze-mysql` 解决服务启动顺序问题
6. 验证所有容器 healthy，测试注册/登录接口正常

## 关键结果
- 修复 `.env` 缺失变量：
  - `MYSQL_DSN="coze:coze123@tcp(mysql:3306)/opencoze?charset=utf8mb4&parseTime=True"`
  - `ES_ADDR="http://elasticsearch:9200"`
  - `COZE_MQ_TYPE="nsq"`，`MQ_NAME_SERVER="nsqd:4150"`
  - MinIO AK/SK 改用字面值 `minioadmin`（不再引用不展开的 bash 变量）
- 修改 docker-compose.yml 添加 coze-server 的 depends_on: coze-mysql
- 所有容器 healthy，HERTZ HTTP server listening on :8888，注册/登录接口正常

## 结论建议
服务已正常运行于 http://localhost:8888。建议后续验证模型管理页面（/admin/#model-management）能否正常调用 LM Studio，以及工作流、Bot 等功能是否正常。