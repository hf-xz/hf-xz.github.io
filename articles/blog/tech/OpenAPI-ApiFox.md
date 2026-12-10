# OpenAPI + Apifox 技术分享

> **主题：从 API 规范到接口协作，再到服务部署**

## 一、时间安排

| 模块 | 内容 | 时长 |
|---|---|---:|
| 1 | API 基础与 OpenAPI 介绍 | 10 分钟 |
| 2 | OpenAPI 规范详解 | 10 分钟 |
| 3 | Apifox 使用与实战演示 | 20 分钟 |
| 4 | Nginx、HTTPS 与证书 | 15 分钟 |
| 5 | 总结与交流 | 5 分钟 |
| **合计** | | **60 分钟** |

---

## 二、API 与 OpenAPI 基础（10 分钟）

### 2.1 什么是 API？

API（Application Programming Interface），即应用程序编程接口。

在 Web 开发中，通常指前后端通过 HTTP 协议进行数据交互的接口。

一个典型的 HTTP 请求包含：

- 请求地址（URL）
- 请求方法（GET、POST、PUT、DELETE）
- 请求头（Headers）
- 请求参数（Query、Path）
- 请求体（Body）

响应通常包含：

- HTTP 状态码
- 响应头
- 响应数据（JSON 等）

### 2.2 传统接口文档的问题

- 文档与代码容易不一致。
- 接口变更后需要手动维护文档。
- 前后端对字段类型、参数含义理解不一致。
- 不同工具之间难以共享接口定义。
- 缺少统一的接口描述标准。

### 2.3 什么是 OpenAPI？

OpenAPI 是一种描述 HTTP API 的开放规范。

它通过 JSON 或 YAML 描述接口，使接口定义能够被不同工具识别和使用。

核心价值：

1. 统一接口描述格式。
2. 规范接口请求和响应结构。
3. 支持接口文档自动生成。
4. 支持接口调试、Mock 和代码生成。
5. 促进前后端协作。

相关概念：

- OpenAPI：API 描述规范。
- Swagger：围绕 OpenAPI 的工具生态，Swagger 曾经也是该规范的名称。
- Apifox：支持 OpenAPI 导入、导出及接口管理的一体化工具。

---

## 三、OpenAPI 规范详解（10 分钟）

### 3.1 OpenAPI 文档结构

一个 OpenAPI 文档主要由以下部分组成：

| 字段 | 说明 |
|---|---|
| openapi | OpenAPI 规范版本 |
| info | API 基本信息 |
| servers | 服务地址 |
| paths | API 路径定义 |
| parameters | 请求参数 |
| requestBody | 请求体 |
| responses | 响应定义 |
| components | 可复用组件 |
| security | 安全认证配置 |
| tags | 接口分组 |

### 3.2 YAML 示例

以用户管理接口为例：

```yaml
openapi: 3.0.3

info:
  title: User API
  description: 用户管理接口
  version: 1.0.0

servers:
  - url: https://api.example.com

paths:
  /api/users/{id}:
    get:
      summary: 获取用户详情
      tags:
        - User
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: 请求成功
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
        email:
          type: string
```

### 3.3 重点知识

**Paths**

定义 API 的访问路径及 HTTP 方法。

**Parameters**

定义请求参数：

- path：路径参数。
- query：URL 查询参数。
- header：请求头参数。
- cookie：Cookie 参数。

**RequestBody**

定义 POST、PUT 等请求的请求体。

**Responses**

定义不同 HTTP 状态码对应的响应结构。

**Components / Schemas**

定义可复用的数据模型。

**$ref**

引用其他位置定义的结构，避免重复编写。

例如：

```yaml
schema:
  $ref: '#/components/schemas/User'
```

### 3.4 OpenAPI 的价值

OpenAPI 不仅仅是一份接口文档，它还是接口协作的标准契约。

一份规范可以被多个工具使用：

- 生成接口文档。
- 导入 Apifox。
- 生成前端请求代码。
- 生成后端接口骨架。
- 自动化接口测试。
- Mock 数据。

---

## 四、Apifox 实战演示（20 分钟）

### 4.1 Apifox 介绍

Apifox 是一款 API 设计、调试、文档、Mock 和自动化测试一体化工具。

主要功能：

- API 接口管理。
- OpenAPI 导入与导出。
- 接口调试。
- 数据模型管理。
- Mock 数据。
- 自动化测试。
- 环境变量管理。

### 4.2 创建项目

演示内容：

1. 创建 API 项目。
2. 创建接口分组。
3. 配置开发、测试、生产环境。
4. 配置环境变量。

例如：

| 环境 | Base URL |
|---|---|
| 开发环境 | http://localhost:8080 |
| 测试环境 | https://test-api.example.com |
| 生产环境 | https://api.example.com |

### 4.3 导入 OpenAPI

演示流程：

1. 准备 OpenAPI YAML 文件。
2. 在 Apifox 中选择导入。
3. 选择 OpenAPI / Swagger 格式。
4. 导入接口定义。
5. 查看自动生成的接口列表。
6. 查看请求参数和响应结构。

重点展示：规范文件如何转换成可管理、可调试的接口。

### 4.4 接口调试

使用用户管理接口进行演示：

| 方法 | 路径 | 功能 |
|---|---|---|
| GET | /api/users | 获取用户列表 |
| POST | /api/users | 创建用户 |
| GET | /api/users/{id} | 获取用户详情 |
| DELETE | /api/users/{id} | 删除用户 |

演示内容：

- 配置请求方法和 URL。
- 配置 Query、Path 参数。
- 配置 Header。
- 配置 JSON Body。
- 发送请求。
- 查看响应状态码和响应数据。

### 4.5 数据模型管理

介绍 Schema 的复用：

- 创建 User 数据模型。
- 定义字段类型。
- 设置必填字段。
- 设置字段描述。
- 多个接口复用同一个模型。

### 4.6 Mock 数据

Mock 的作用：

当后端接口尚未开发完成时，可以通过 Mock 模拟接口响应。

价值：

- 前端可以提前开始开发。
- 不依赖真实后端服务。
- 方便构造不同场景的数据。
- 降低前后端开发的等待成本。

### 4.7 自动化测试

介绍基本的接口断言：

- HTTP 状态码是否为 200。
- 响应数据是否包含指定字段。
- 返回字段类型是否符合预期。
- 接口是否满足业务要求。

---

## 五、Nginx、HTTPS 与证书（15 分钟）

这一部分重点介绍 HTTPS 的工作原理、证书申请和实际部署。

### 5.1 Nginx 是什么？

Nginx 是一个高性能的 Web 服务器，也经常用于反向代理。

常见用途：

- 静态资源托管。
- 反向代理。
- HTTPS 终止。
- 负载均衡。
- 多个服务统一入口。

### 5.2 反向代理

典型请求链路：

```text
客户端
  |
  | https://api.example.com
  v
Nginx (443)
  |
  | proxy_pass
  v
后端服务 (127.0.0.1:8080)
  |
  v
API 接口
```

Nginx 配置示例：

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

重点理解：

- 客户端访问的是 Nginx。
- Nginx 将请求转发给后端服务。
- 后端不一定需要直接暴露公网端口。
- 多个域名可以通过不同的 server 配置代理不同服务。

### 5.3 HTTP 与 HTTPS

HTTP 是明文传输协议，数据在传输过程中可能被窃听或篡改。

HTTPS = HTTP + TLS。

HTTPS 主要提供：

1. 机密性：防止传输内容被窃听。
2. 完整性：防止传输内容被恶意篡改。
3. 身份认证：验证服务端身份，降低中间人攻击风险。

常见端口：

| 协议 | 默认端口 |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |

### 5.4 SSL/TLS 证书是什么？

日常所说的 SSL 证书，实际上主要指 TLS 使用的数字证书。

证书通常包含：

- 域名信息。
- 证书持有者信息。
- 公钥。
- 证书有效期。
- 颁发机构信息。
- CA 的数字签名。

证书的核心作用：

**证明某个公钥与某个域名之间存在经过可信 CA 验证的绑定关系。**

例如：

```text
域名：api.example.com

公钥：Public Key

颁发机构：Let's Encrypt

有效期：2026-11-01 ~ 2027-01-30

CA 签名：用于验证证书真实性
```

### 5.5 证书与非对称加密的关系

这是本次分享值得重点讲解的内容。

首先理解非对称加密：

非对称密码体系有一对密钥：

- 公钥（Public Key）：可以公开。
- 私钥（Private Key）：必须妥善保管，不能泄露。

两者在数学上存在关联，但无法在可行计算时间内从公钥推导出私钥。

常见用途：

**1. 公钥加密，私钥解密**

在适用的非对称加密算法中，可以使用接收方公钥加密数据，再由对应私钥解密。

**2. 私钥签名，公钥验签**

使用私钥生成数字签名，其他人使用公钥验证签名。

注意：数字签名不是简单地用私钥加密数据。

#### 证书如何利用非对称密码？

可以把证书理解为一份由可信 CA 签发的身份凭证。

其过程如下：

1. 服务器生成一对公私钥。
2. 服务器保留私钥，不能对外泄露。
3. 服务器将公钥和域名等信息提交给 CA。
4. CA 验证域名控制权。
5. CA 使用自己的私钥对证书内容签名。
6. 浏览器使用信任的 CA 公钥验证证书签名。
7. 验证通过后，浏览器可以确认该证书中的公钥与目标域名的绑定关系。

简单示意：

```text
              CA
               |
               | 使用 CA 私钥签名
               v
        数字证书 Certificate
        ├── 域名
        ├── 服务器公钥
        ├── 有效期
        └── CA 数字签名
               |
               v
            浏览器
               |
               | 使用可信 CA 公钥验证
               v
        验证证书是否可信
```

#### HTTPS 握手时发生了什么？

以现代 TLS 1.3 为例：

1. 客户端发起 TLS 握手。
2. 服务端发送证书。
3. 客户端验证证书链、域名和有效期。
4. 双方通过临时密钥交换机制（通常是 ECDHE）协商共享密钥。
5. 双方派生出会话密钥。
6. 后续 HTTP 数据通过对称加密进行传输。

这里有一个重要知识点：

**现代 HTTPS 并不是简单地使用证书中的公钥加密整个 HTTP 数据。**

实际上：

- 证书用于身份认证。
- 证书中的公钥用于验证服务端身份相关的签名。
- ECDHE 等机制用于协商共享密钥。
- 后续通信使用效率更高的对称加密算法。

TLS 1.3 中，证书通常通过 CertificateVerify 消息中的数字签名证明服务端持有对应私钥。

这样既保证了身份可信，也能建立安全的加密通信。

### 5.6 如何申请 HTTPS 证书？

以 Let's Encrypt 为例。

Let's Encrypt 是一个提供免费 TLS 证书的 CA。

常见申请方式：

**方式一：Certbot**

在 Linux 服务器上安装 Certbot，通过 ACME 协议自动申请和配置证书。

常见命令：

```bash
# 安装后查看版本
certbot --version

# 申请证书并自动配置 Nginx
sudo certbot --nginx -d api.example.com

# 查看已有证书
sudo certbot certificates

# 测试自动续期
sudo certbot renew --dry-run
```

**方式二：手动申请**

使用 Certbot 的 certonly 模式，单独申请证书，再手动配置 Nginx。

```bash
sudo certbot certonly --nginx -d api.example.com
```

常见验证方式：

- HTTP-01：通过 HTTP 路径验证域名控制权。
- DNS-01：通过添加 DNS TXT 记录验证域名控制权。

补充：

- HTTP-01 通常需要公网能够访问 80 端口。
- DNS-01 需要配置指定的 TXT 记录，适合通配符证书申请。
- 申请证书之前，需要确保域名控制权验证能够通过。

### 5.7 如何在 Nginx 中使用证书？

申请成功后，通常会得到：

```text
fullchain.pem
privkey.pem
```

其中：

| 文件 | 作用 |
|---|---|
| fullchain.pem | 服务器证书及中间证书链 |
| privkey.pem | 服务器私钥 |

Nginx 配置：

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

HTTP 自动跳转 HTTPS：

```nginx
server {
    listen 80;
    server_name api.example.com;

    return 301 https://$host$request_uri;
}
```

检查并重新加载：

```bash
# 检查 Nginx 配置
sudo nginx -t

# 重新加载配置
sudo nginx -s reload
```

### 5.8 证书使用注意事项

- 私钥文件不能泄露。
- 不要将私钥提交到 Git 仓库。
- 证书具有有效期，需要及时续期。
- 证书域名必须与访问域名匹配。
- Nginx 应正确配置完整证书链。
- 证书续期后，必要时需要重新加载 Nginx。

---

## 六、总结与交流（5 分钟）

回顾本次分享的知识：

| 技术 | 主要作用 |
|---|---|
| OpenAPI | 定义 API 规范 |
| Apifox | 接口管理、调试、Mock、测试 |
| Nginx | Web 服务、反向代理 |
| DNS | 域名解析 |
| TLS 证书 | 验证服务端身份 |
| 非对称密码 | 身份认证、数字签名及密钥交换相关机制 |
| HTTPS | 提供安全的 HTTP 通信 |

### 核心观点

1. OpenAPI 是前后端协作的接口契约。
2. Apifox 能够让接口设计、调试和测试更加规范。
3. Nginx 可以作为服务统一入口，完成反向代理和 HTTPS 终止。
4. HTTPS 不只是加密，更重要的是通过证书建立可信的服务端身份认证。
5. 一套规范的接口开发流程，能够降低沟通成本，提高开发效率。

**最终串联：**

```text
OpenAPI
   |
   v
接口规范定义
   |
   v
Apifox
   |
   v
接口管理 / 调试 / Mock / 测试
   |
   v
服务部署
   |
   v
Nginx 反向代理
   |
   v
TLS 证书 + HTTPS
   |
   v
安全访问 API
```

---

## 七、参考资料

- OpenAPI Specification：https://spec.openapis.org/oas/latest.html
- Apifox 官方文档：https://docs.apifox.com/
- Nginx 官方文档：https://nginx.org/en/docs/
- Let's Encrypt：https://letsencrypt.org/
- Certbot：https://certbot.eff.org/
- TLS 1.3 RFC：https://www.rfc-editor.org/rfc/rfc8446
