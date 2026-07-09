# AGENTS.md

## Cursor Cloud specific instructions

Blog_OS 是单体 Django 博客项目（Python 3.12 + uv 管理依赖），代码在 `blog/`。标准安装/运行命令见 `README.md`，此处只记录云端环境里非显而易见的注意事项。

### 服务与启动

依赖服务不会随 VM 自动启动，每个会话需手动拉起：

- MySQL：`sudo service mysql start`
- Redis：`sudo service redis-server start`
- Web（开发服务器）：在 `blog/` 目录下 `uv run python manage.py runserver 0.0.0.0:8000`
- Celery worker（异步任务，可选）：在 `blog/` 目录下 `uv run celery -A config.celery_init worker -l info`

### 关键 gotcha

- Django settings 模块是 `config.settings`，命令必须在 `blog/` 目录里运行（或用根目录的 `blog/manage.py`）。Celery app 标签在 `blog/` 目录里是 `config.celery_init`（不是 README 写的 `blog.config.celery_init`）。
- 数据库：MySQL 已配好 `root@127.0.0.1` 空密码 + `blog_os` 库，正好匹配 `settings.py` 的默认值，所以**无需设置任何 `DB_*` 环境变量**即可连接。`docker-compose.yml` 里传的是 `MYSQL_*` 变量而 settings 读的是 `DB_*`，两者不匹配（已知问题，本地开发不走 Docker 可忽略）。
- 依赖用 `uv sync` 安装到 `/workspace/.venv`，所有 Python 命令用 `uv run ...`。
- 测试：CI（`.github/workflows/main-branch-pr-merge.yml`）只跑 `manage.py check` + 迁移 + 启动冒烟，lint（flake8/black/isort）是 `continue-on-error`。直接跑 `manage.py test` 会有 2 个 ImportError（35 个里 33 通过）——因为 `blog/` 本身是包且 `manage.py` 同时把 `/workspace` 和 `/workspace/blog` 加进了 `sys.path`，导致同一模块被按 `apps.*` 和 `blog.apps.*` 两条路径重复发现、app_label 冲突。这是既有问题，与环境无关。
- Celery beat 用 `django_celery_beat` 的 DatabaseScheduler，但 `django-celery-beat` 不在依赖里、也不在 `INSTALLED_APPS`，直接起 beat 会失败；beat 是可选的定时任务，一般不需要。
