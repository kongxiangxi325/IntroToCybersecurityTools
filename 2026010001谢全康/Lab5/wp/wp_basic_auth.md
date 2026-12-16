# WP：基础认证

> **CTFHub 路径**：技能树 → Web → Web 前置技能 → HTTP 协议 → 基础认证
> **任务**：按题目提示完成 HTTP Basic 认证，拿到 flag。
> **提示**：观察 `401 Unauthorized` 响应和 `WWW-Authenticate: Basic` 响应头。Basic 认证把 `用户名:密码` 做 Base64 编码后放在 `Authorization` 请求头里，Base64 不是加密。
> **截图要求**：能看到 `Authorization: Basic ...` 请求头，以及认证成功后的 flag 或页面。

---

## 题目信息

| 项目 | 内容 |
| --- | --- |
| 环境地址 | http://challenge-b4c49675d437dd94.sandbox.ctfhub.com:10800/flag.html |
| Flag | ctfhub{c3e3a1c7d0f2f8b9b35c7334} |

## 解题过程

打开首页后，页面提示 `Here is your flag: click`，链接指向 `/flag.html`。我直接访问 `/flag.html`，收到 `401 Unauthorized`，响应头里的 `WWW-Authenticate: Basic realm="Do u know admin ?"` 说明这是 HTTP Basic 认证，而且 realm 提示用户名很可能是 `admin`。题目还提供了附件，下载解压后是一个 `10_million_password_list_top_100.txt`，里面有 100 个常见弱密码。我在 Kali 里用 Python 的 `urllib` 读字典逐个尝试：把 `admin:候选密码` 做 Base64 放进 `Authorization: Basic ...` 请求头去访问 `/flag.html`，前 93 个都还是 401，第 94 个密码 `access` 返回了 200，响应体就是 `ctfhub{c3e3a1c7d0f2f8b9b35c7334}`。截图里用 `curl -v -u admin:access` 复现了成功请求，请求头显示 `Authorization: Basic YWRtaW46YWNjZXNz`，响应 200 并返回 flag。

## 关键请求/响应

```http
GET /flag.html HTTP/1.1
Host: challenge-b4c49675d437dd94.sandbox.ctfhub.com:10800
Authorization: Basic YWRtaW46YWNjZXNz

HTTP/1.1 200 OK
Server: openresty/1.21.4.2
Content-Type: text/html; charset=utf-8
Content-Length: 33

ctfhub{c3e3a1c7d0f2f8b9b35c7334}
```

未带认证信息时服务器返回：

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Do u know admin ?"
```

其中 `YWRtaW46YWNjZXNz` 是 `admin:access` 的 Base64 编码。

## 原理与复盘

HTTP Basic 认证要求客户端把用户名和密码用冒号连接成 `用户名:密码`，再做 **Base64 编码**，放在请求头 `Authorization: Basic <编码结果>` 里发送。Base64 只是可逆的编码方式，不是加密：任何人拿到 `YWRtaW46YWNjZXNz` 都能解码出 `admin:access`，而且在没有 HTTPS 时明文等价传输，可以被抓包和重放。本题也说明弱口令很危险，附件里前 100 个常见密码就能在第 94 次命中，服务端应使用强密码策略并限制尝试频率。

---

## 截图

![基础认证](../imgs/lab5_basic_auth.png)

> 可以在这份 WP 中另加过程截图；检查时只看指定图片，额外图片不检查。
