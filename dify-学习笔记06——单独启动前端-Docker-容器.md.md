以下是“**单独启动前端 Docker 容器**”：

---

### 单独启动前端 Docker 容器

在进行后端开发时，如果你只需要从源代码启动后端服务，而**不需要本地构建和启动前端项目**，你可以通过拉取 Docker 镜像并运行容器来直接启动前端服务。就是说自己写或者改动后端，然后前段直接使用dify现成的。具体步骤如下：

---

#### 从 DockerHub 拉取前端服务的 Docker 镜像并运行：

```bash
docker run -it -p 3000:3000 \
-e CONSOLE_URL=http://127.0.0.1:5001 \
-e APP_URL=http://127.0.0.1:5001 \
langgenius/dify-web:latest
```

---

#### 从源代码构建 Docker 镜像并运行

**构建前端镜像：**

```bash
cd web && docker build . -t dify-web
```

**启动前端镜像：**

```bash
docker run -it -p 3000:3000 \
-e CONSOLE_URL=http://127.0.0.1:5001 \
-e APP_URL=http://127.0.0.1:5001 \
dify-web
```

> 当控制台域名（Console）和 Web 应用域名不同的时候，可以分别设置 `CONSOLE_URL` 和 `APP_URL` 环境变量。

---

#### 本地访问

打开浏览器访问：

```
http://127.0.0.1:3000
```

---

需要我帮你整理成一份完整的部署流程文档吗？