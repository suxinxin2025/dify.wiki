<html>
<body>
<!--StartFragment--><html><head></head><body><p>以下是“使用 aaPanel 部署 Dify”：</p>
<hr>
<h3>使用 aaPanel 部署</h3>
<hr>
<h4>前置条件</h4>
<p>在安装 Dify 之前，请确保您的机器满足以下最低系统要求：</p>
<ul>
<li>
<p><strong>CPU</strong>：不少于 2 核心</p>
</li>
<li>
<p><strong>内存</strong>：不少于 4 GB</p>
</li>
</ul>

操作系统 | 软件 | 说明
-- | -- | --
Linux 平台 | aaPanel 7.0.11 或更高版本 | 请参考 aaPanel 安装指南 以获取安装详情。


<hr>
<h4>部署步骤</h4>
<ol>
<li>
<p>登录到 aaPanel，在菜单栏中点击 <strong>Docker</strong>。</p>
</li>
<li>
<p>如果是第一次使用，会提示你安装 Docker 和 Docker Compose 服务，点击 <strong>立即安装</strong>。如果已经安装，请忽略此步骤。</p>
</li>
<li>
<p>安装完成后，前往 <strong>一键部署</strong> 中找到 <strong>Dify</strong> 并点击安装。</p>
</li>
<li>
<p>配置基础信息（如域名、端口等），完成安装。</p>
</li>
</ol>
<blockquote>
<p><strong>重要提示：</strong></p>
<ul>
<li>
<p><strong>域名可选</strong>：若填写了域名，可通过【网站】→【反向代理项目】进行管理，无需勾选“允许外部访问”；若未填写域名，则需勾选“允许外部访问”才能通过端口访问。</p>
</li>
<li>
<p><strong>默认信息</strong>：</p>
<ul>
<li>
<p>应用名称：默认 <code inline="">Dify-characters</code></p>
</li>
<li>
<p>版本选择：默认 <code inline="">latest</code></p>
</li>
<li>
<p>域名：如需通过域名访问，请设置并将域名解析到服务器</p>
</li>
<li>
<p>允许外部访问：如需通过 IP+端口方式访问，请勾选。若设置了域名，此处请勿勾选。</p>
</li>
<li>
<p>端口：默认 <code inline="">8088</code>，可自行修改。</p>
</li>
</ul>
</li>
</ul>
</blockquote>
<p>提交后，面板会自动初始化应用，过程约 1~3 分钟。初始化完成后即可访问。</p>
<hr>
<h4>访问 Dify</h4>
<p>管理员初始化页面（设置管理员账户）：</p>
<pre><code class="language-bash"># 若设置了域名
http://yourdomain/install

# 若通过 IP+端口访问
http://your_server_ip:8088/install
</code></pre>
<p>Dify 网页访问地址：</p>
<pre><code class="language-bash"># 若设置了域名
http://yourdomain/

# 若通过 IP+端口访问
http://your_server_ip:8088/
</code></pre>
<hr>
<p>是否还需要我帮你翻译后续的部署或配置文档？</p></body></html><!--EndFragment-->
</body>
</html>以下是“使用 aaPanel 部署 Dify”部分的中文翻译：

---

### 使用 aaPanel 部署

---

#### 前置条件

在安装 Dify 之前，请确保您的机器满足以下最低系统要求：

- **CPU**：不少于 2 核心  
- **内存**：不少于 4 GB  

| 操作系统 | 软件 | 说明 |
|----------|------|------|
| Linux 平台 | aaPanel 7.0.11 或更高版本 | 请参考 [[aaPanel 安装指南](https://www.aapanel.com/docs/)](https://www.aapanel.com/docs/) 以获取安装详情。 |

---

#### 部署步骤

1. 登录到 aaPanel，在菜单栏中点击 **Docker**。
2. 如果是第一次使用，会提示你安装 Docker 和 Docker Compose 服务，点击 **立即安装**。如果已经安装，请忽略此步骤。
3. 安装完成后，前往 **一键部署** 中找到 **Dify** 并点击安装。
4. 配置基础信息（如域名、端口等），完成安装。

> **重要提示：**
>
> - **域名可选**：若填写了域名，可通过【网站】→【反向代理项目】进行管理，无需勾选“允许外部访问”；若未填写域名，则需勾选“允许外部访问”才能通过端口访问。
> - **默认信息**：
>   - 应用名称：默认 `Dify-characters`
>   - 版本选择：默认 `latest`
>   - 域名：如需通过域名访问，请设置并将域名解析到服务器
>   - 允许外部访问：如需通过 IP+端口方式访问，请勾选。若设置了域名，此处请勿勾选。
>   - 端口：默认 `8088`，可自行修改。

提交后，面板会自动初始化应用，过程约 1~3 分钟。初始化完成后即可访问。

---

#### 访问 Dify

管理员初始化页面（设置管理员账户）：

```bash
# 若设置了域名
http://yourdomain/install

# 若通过 IP+端口访问
http://your_server_ip:8088/install
```

Dify 网页访问地址：

```bash
# 若设置了域名
http://yourdomain/

# 若通过 IP+端口访问
http://your_server_ip:8088/
```

---

