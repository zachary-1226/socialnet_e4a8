# SocialNet

一个个人专用的轻量化社交网络后台系统，支持完整的用户管理与内容分发能力。

### 如何运行

1. 确保本地 Python 环境已就绪，并安装所需的库依赖。
2. 运行数据库迁移：
   ```bash
   python socialnet_engine.py migrate
   ```
3. 启动主服务：
   ```bash
   python socialnet_engine.py runserver
   ```
