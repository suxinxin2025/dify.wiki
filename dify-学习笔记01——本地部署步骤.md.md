<html>
<body>
<!--StartFragment--><html><head></head><body><p>以下是该英文部署指南的中文翻译（<strong>本地源码启动 Dify</strong>）：</p>
<hr>
<h3>🧰 准备工作</h3>
<h4>✅ 安装 Docker 和 Docker Compose</h4>
<p>在安装 Dify 之前，请确保你的机器满足以下最低系统要求：</p>

项目 | 要求
-- | --
CPU | 至少 2 核
内存 | 至少 4 GiB


<blockquote>
<p>如果你需要使用 OpenAI TTS 功能，则系统中必须安装 <code inline="">FFmpeg</code>。详见文档链接。</p>
</blockquote>
<hr>
<h3>🚀 克隆 Dify 仓库</h3>
<pre><code class="language-bash">git clone https://github.com/langgenius/dify.git
</code></pre>
<hr>
<h3>📦 使用 Docker Compose 启动中间件</h3>
<p>中间件包括数据库（如 PostgreSQL、Redis、Weaviate）以及一些扩展服务（如沙盒、插件守护进程）：</p>
<pre><code class="language-bash">cd docker
cp middleware.env.example middleware.env
docker compose -f docker-compose.middleware.yaml up -d
</code></pre>
<hr>
<h3>🧠 启动后端服务</h3>
<h4>1. 安装 Python 3.12（推荐用 pyenv）</h4>
<pre><code class="language-bash">pyenv install 3.12
pyenv global 3.12
</code></pre>
<hr>
<h4>2. 启动 API 服务</h4>
<pre><code class="language-bash">cd api
cp .env.example .env

# 生成并写入 SECRET_KEY
awk -v key="$(openssl rand -base64 42)" '/^SECRET_KEY=/ {sub(/=.*/, "=" key)} 1' .env &gt; temp_env &amp;&amp; mv temp_env .env
</code></pre>
<p>安装依赖（使用 <code inline="">uv</code>，一个更快的 Python 依赖管理工具）：</p>
<pre><code class="language-bash">uv sync
</code></pre>
<p>执行数据库迁移：</p>
<pre><code class="language-bash">uv run flask db upgrade
</code></pre>
<p>启动 API 服务：</p>
<pre><code class="language-bash">uv run flask run --host 0.0.0.0 --port=5001 --debug
</code></pre>
<hr>
<h4>3. 启动 Worker 服务（处理异步任务）</h4>
<ul>
<li>
<p>macOS / Linux：</p>
</li>
</ul>
<pre><code class="language-bash">uv run celery -A app.celery worker -P gevent -c 1 --loglevel INFO -Q dataset,generation,mail,ops_trace
</code></pre>
<ul>
<li>
<p>Windows：</p>
</li>
</ul>
<pre><code class="language-bash">uv run celery -A app.celery worker -P solo --without-gossip --without-mingle -Q dataset,generation,mail,ops_trace --loglevel INFO
</code></pre>
<hr>
<h3>🌐 启动前端服务 Web</h3>
<h4>环境准备</h4>
<ul>
<li>
<p>Node.js v18+（推荐 v22 LTS）：<a href="https://nodejs.org/en/download">https://nodejs.org/en/download</a></p>
</li>
<li>
<p>安装 PNPM：</p>
</li>
</ul>
<pre><code class="language-bash">npm i -g pnpm
</code></pre>
<h4>启动流程：</h4>
<pre><code class="language-bash">cd web
pnpm install --frozen-lockfile
</code></pre>
<p>创建 <code inline="">.env.local</code> 文件，并配置如下环境变量：</p>
<pre><code class="language-ini">NEXT_PUBLIC_DEPLOY_ENV=DEVELOPMENT
NEXT_PUBLIC_EDITION=SELF_HOSTED
NEXT_PUBLIC_API_PREFIX=http://localhost:5001/console/api
NEXT_PUBLIC_PUBLIC_API_PREFIX=http://localhost:5001/api
</code></pre>
<p>构建并启动：</p>
<pre><code class="language-bash">pnpm build
pnpm start
</code></pre>
<p>默认会运行在：<a href="http://localhost:3000/">http://localhost:3000</a></p>
<hr>
<h3>🎉 访问 Dify</h3>
<p>打开浏览器访问：</p>
<pre><code>http://127.0.0.1:3000
</code></pre>
<p>即可使用完整功能。干杯！🍻</p>
<hr>
<p>你要我给你做一个“一键部署脚本”或者更简单的中文步骤总结吗？</p></body></html><!--EndFragment-->
</body>
</html>以下是该英文部署指南的中文翻译（**本地源码启动 Dify**）：

---

### 🧰 准备工作

#### ✅ 安装 Docker 和 Docker Compose

在安装 Dify 之前，请确保你的机器满足以下最低系统要求：

| 项目 | 要求 |
|------|------|
| **CPU** | 至少 2 核 |
| **内存** | 至少 4 GiB |

| 操作系统 | 所需软件 | 说明 |
|----------|----------|------|
| macOS 10.14+ | Docker Desktop | 虚拟机需设置为至少 2 个 vCPU 和 8 GB 内存，否则可能安装失败。详见 [[Docker Desktop 安装指南](https://docs.docker.com/desktop/install/mac/)](https://docs.docker.com/desktop/install/mac/) |
| Linux | Docker 19.03+<br>Docker Compose 1.25.1+ | 参考官方的 [[Docker 安装指南](https://docs.docker.com/engine/install/)](https://docs.docker.com/engine/install/) 和 [[Compose 安装指南](https://docs.docker.com/compose/install/)](https://docs.docker.com/compose/install/) |
| Windows (启用 WSL 2) | Docker Desktop | 建议将源码和绑定到 Linux 容器的数据放在 WSL2 的 Linux 文件系统中。详见 [[WSL2 安装指南](https://docs.docker.com/desktop/windows/wsl/)](https://docs.docker.com/desktop/windows/wsl/) |

> 如果你需要使用 OpenAI TTS 功能，则系统中必须安装 `FFmpeg`。详见文档链接。

---

### 🚀 克隆 Dify 仓库

```bash
git clone https://github.com/langgenius/dify.git
```

---

### 📦 使用 Docker Compose 启动中间件

中间件包括数据库（如 PostgreSQL、Redis、Weaviate）以及一些扩展服务（如沙盒、插件守护进程）：

```bash
cd docker
cp middleware.env.example middleware.env
docker compose -f docker-compose.middleware.yaml up -d
```

---

### 🧠 启动后端服务

#### 1. 安装 Python 3.12（推荐用 pyenv）

```bash
pyenv install 3.12
pyenv global 3.12
```

---

#### 2. 启动 API 服务

```bash
cd api
cp .env.example .env

# 生成并写入 SECRET_KEY
awk -v key="$(openssl rand -base64 42)" '/^SECRET_KEY=/ {sub(/=.*/, "=" key)} 1' .env > temp_env && mv temp_env .env
```

安装依赖（使用 `uv`，一个更快的 Python 依赖管理工具）：

```bash
uv sync
```

执行数据库迁移：

```bash
uv run flask db upgrade
```

启动 API 服务：

```bash
uv run flask run --host 0.0.0.0 --port=5001 --debug
```

---

#### 3. 启动 Worker 服务（处理异步任务）

- macOS / Linux：

```bash
uv run celery -A app.celery worker -P gevent -c 1 --loglevel INFO -Q dataset,generation,mail,ops_trace
```

- Windows：

```bash
uv run celery -A app.celery worker -P solo --without-gossip --without-mingle -Q dataset,generation,mail,ops_trace --loglevel INFO
```

---

### 🌐 启动前端服务 Web

#### 环境准备

- Node.js v18+（推荐 v22 LTS）：[https://nodejs.org/en/download](https://nodejs.org/en/download)
- 安装 PNPM：

```bash
npm i -g pnpm
```

#### 启动流程：

```bash
cd web
pnpm install --frozen-lockfile
```

创建 `.env.local` 文件，并配置如下环境变量：

```ini
NEXT_PUBLIC_DEPLOY_ENV=DEVELOPMENT
NEXT_PUBLIC_EDITION=SELF_HOSTED
NEXT_PUBLIC_API_PREFIX=http://localhost:5001/console/api
NEXT_PUBLIC_PUBLIC_API_PREFIX=http://localhost:5001/api
```

构建并启动：

```bash
pnpm build
pnpm start
```

默认会运行在：http://localhost:3000/

---

### 🎉 访问 Dify

打开浏览器访问：

```
http://127.0.0.1:3000
```

即可使用完整功能。干杯！🍻

---

你要我给你做一个“一键部署脚本”或者更简单的中文步骤总结吗？