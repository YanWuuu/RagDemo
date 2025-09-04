# RAG项目 Docker部署指南

## 项目简介
这是一个基于RAG（检索增强生成）技术的智能问答系统，支持PDF、TXT、DOCX文档解析和智能问答。

## 功能特性
- 📄 支持多种文档格式：PDF、TXT、DOCX
- 🤖 智能文档分块和向量检索
- 💬 流式对话响应
- 🗃️ 对话历史持久化存储
- 🎤 语音识别和语音播放
- 🌐 联网搜索功能
- 🐳 Docker容器化部署

## Docker部署

### 前置要求
- Docker Desktop（Windows/Mac）或 Docker Engine（Linux）
- Docker Compose

### 快速部署

#### Windows用户
```bash
# 双击运行批处理文件
deploy.bat
```

#### Linux/Mac用户
```bash
# 给脚本执行权限
chmod +x deploy.sh

# 运行部署脚本
./deploy.sh
```

#### 手动部署
```bash
# 1. 构建镜像
docker-compose build

# 2. 启动服务
docker-compose up -d

# 3. 查看状态
docker-compose ps

# 4. 查看日志
docker-compose logs -f
```

### 访问应用
- 聊天界面：http://localhost:8000/static/chat.html
- 文档管理：http://localhost:8000/static/documents.html
- 健康检查：http://localhost:8000/health

## Docker管理命令

### 基本操作
```bash
# 启动服务
docker-compose up -d

# 停止服务
docker-compose down

# 重启服务
docker-compose restart

# 查看日志
docker-compose logs -f

# 查看服务状态
docker-compose ps
```

### 数据管理
```bash
# 进入容器
docker-compose exec rag-app bash

# 备份数据库
docker cp rag-demo:/app/chat_history.db ./backup/

# 清理未使用的镜像
docker system prune
```

## 环境配置

### API密钥配置
在app.py中修改以下配置：

```python
# OpenAI API配置
client = OpenAI(
    api_key="your-api-key",  # 替换为您的API密钥
    base_url="https://api.deepseek.com"  # 或其他API地址
)
```

### 网络搜索配置
如需启用联网搜索，请在app.py中配置：

```python
# Google搜索API配置
api_key = "your-google-api-key"
search_engine_id = "your-search-engine-id"
```

## 数据持久化

项目使用Docker volumes持久化以下数据：
- `chat_history.db` - 聊天历史数据库
- `docs/` - 上传的文档文件
- `local_m3e_model/` - 本地嵌入模型
- `m3e_faiss_index.bin` - FAISS索引文件
- `chunks_mapping.npy` - 文档块映射文件

## 故障排除

### 常见问题

1. **端口冲突**
   ```bash
   # 修改docker-compose.yml中的端口映射
   ports:
     - "8001:8000"  # 将本地端口改为8001
   ```

2. **内存不足**
   ```bash
   # 为Docker分配更多内存（至少4GB）
   # 在Docker Desktop设置中调整
   ```

3. **模型下载失败**
   ```bash
   # 手动下载模型到local_m3e_model目录
   # 或使用代理网络
   ```

### 查看详细日志
```bash
# 查看容器日志
docker-compose logs rag-app

# 实时监控日志
docker-compose logs -f rag-app
```

## 开发模式

### 本地开发
```bash
# 1. 创建虚拟环境
python -m venv .venv

# 2. 激活虚拟环境
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # Linux/Mac

# 3. 安装依赖
pip install -r requirements.txt

# 4. 运行应用
python app.py
```

### 开发环境Docker
```bash
# 使用开发模式启动（代码热重载）
docker-compose -f docker-compose.dev.yml up -d
```

## 性能优化

### 资源配置
- CPU：建议2核以上
- 内存：建议4GB以上
- 存储：建议10GB以上可用空间

### 生产部署建议
1. 使用多阶段构建减少镜像大小
2. 配置日志轮转防止日志文件过大
3. 使用环境变量管理敏感配置
4. 配置健康检查和自动重启
5. 使用反向代理（nginx）处理静态文件

## 更新升级

```bash
# 1. 停止服务
docker-compose down

# 2. 拉取最新代码
git pull

# 3. 重新构建
docker-compose build --no-cache

# 4. 启动服务
docker-compose up -d
```

## 支持与反馈

如遇到问题，请检查：
1. Docker和Docker Compose版本
2. 系统资源使用情况
3. 网络连接状态
4. API密钥配置正确性
