# AWS Gemini PDF Summarizer

基于 Flask、Gemini、Amazon S3 与 PostgreSQL 的 PDF 摘要应用。用户上传 PDF 后，系统保存文件、调用大模型生成摘要与关键要点，并通过网页查看结果和历史记录。

## 项目背景与个人工作

COMP5349 Cloud Computing 课程实践，由韦京良独立完成应用代码、云服务配置与部署、测试和报告。该事实由作者确认；课程项目不代表企业生产系统。

## Architecture

```mermaid
flowchart LR
 Browser[Upload PDF] --> Flask
 Flask --> S3[Amazon S3: original file]
 Flask --> Gemini[Gemini Files API and summarization]
 Gemini --> Flask
 Flask --> DB[(PostgreSQL: metadata and summary)]
 DB --> UI[Result and history pages]
```

## 技术设计

- 文件与业务记录分离：S3 保存原文件，PostgreSQL 保存文件索引、摘要、状态和时间。
- 模型文件生命周期：上传到 Gemini Files API 后轮询处理状态，再执行摘要请求。
- 提示词约束输出 3–5 句摘要及三个关键要点。
- 查询使用参数化 SQL；网页提供上传、结果和历史查询入口。
- 发布版本将部署配置从源码移至环境变量；不包含真实凭据和用户文档。

## Run

Python 3.10+，可用的 S3 bucket、PostgreSQL 及 Gemini API 权限。

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
# 按 .env.example 将变量设置到当前进程；文件本身不会自动加载。
$env:AWS_REGION = "us-east-1"
$env:S3_BUCKET_NAME = "your-bucket"
$env:DB_HOST = "your-postgres-host"
$env:DB_USER = "your-user"
$env:DB_PASSWORD = "your-password"
$env:GOOGLE_API_KEY = "your-key"
$env:FLASK_SECRET_KEY = "your-random-session-secret"
psql -h $env:DB_HOST -U $env:DB_USER -d postgres -f schema.sql
.\.venv\Scripts\python app.py
```

打开 http://127.0.0.1:5000 。AWS 凭据通过 SDK 默认凭据链或实例角色提供，不写入代码。

## 验证与边界

本次发布检查包括 Python 语法解析、配置脱敏、SQL 字段核对，以及 Flask 首页、非法扩展名拒绝和模拟外部服务的上传完整链路；未重新创建 AWS 资源或调用付费模型验证。发布副本使用跨平台临时目录并默认关闭 debug。原始版本使用 `google-generativeai` SDK，依赖版本保留；运行前需确认账户支持的模型和 SDK 兼容性。

当前请求链路同步等待模型；尚未实现任务队列、用户认证、OCR、引文溯源或大规模并发控制。可量化的后续评估包括端到端耗时、摘要事实一致性、失败率与每份文档成本，当前不提供未经测量的指标。
