# WP：Cookie

> **CTFHub 路径**：技能树 → Web → Web 前置技能 → HTTP 协议 → Cookie
> **任务**：按题目提示修改 Cookie，拿到 flag。
> **提示**：在 DevTools 的 Application/Storage → Cookies 中查看 Cookie，或在 Burp 的请求头中查看。修改后重放请求，观察页面变化。
> **截图要求**：能看到修改后的 Cookie 请求头，以及服务器返回的 flag 或成功页面。

---

## 题目信息

| 项目 | 内容 |
| --- | --- |
| 环境地址 | http://challenge-826c64f2b072bd07.sandbox.ctfhub.com:10800/ |
| Flag | ctfhub{7367bddfb08fa43d42070ea2} |

## 解题过程

第一次访问根路径 `/` 时，响应头里有 `Set-Cookie: admin=0`，页面正文是 `hello guest. only admin can get flag.`，说明服务器给游客发了一个值为 0 的 `admin` Cookie，并用这个 Cookie 判断你是不是管理员。我在 Kali 的浏览器 DevTools → Application → Cookies 中也能看到这个 `admin=0`，知道它可以被客户端改掉。于是我在 Kali 终端用 `curl -v -b 'admin=1'` 重放请求，把请求头里的 Cookie 改成 `admin=1`；这次服务器返回 `200 OK`，响应体直接给出了 flag `ctfhub{7367bddfb08fa43d42070ea2}`。截图里能看到 curl 发出的请求头 `Cookie: admin=1` 以及返回的 flag。

## 关键请求/响应

```http
GET / HTTP/1.1
Host: challenge-826c64f2b072bd07.sandbox.ctfhub.com:10800
Cookie: admin=1

HTTP/1.1 200 OK
Server: openresty/1.21.4.2
Content-Type: text/html; charset=UTF-8
X-Powered-By: PHP/5.6.40

ctfhub{7367bddfb08fa43d42070ea2}
```

作为对比，未修改 Cookie 时服务器返回：

```http
HTTP/1.1 200 OK
Set-Cookie: admin=0
Content-Type: text/html; charset=UTF-8

hello guest. only admin can get flag.
```

## 原理与复盘

Cookie 是放在 HTTP **请求头** 里的一段键值对（如 `Cookie: admin=1`），浏览器会在之后的同源请求中自动携带；服务器也可以在下发响应时用 `Set-Cookie` 让浏览器保存。本题服务端直接相信客户端上送的 `admin` Cookie 来决定身份，而且没有做签名或服务端会话校验，所以把 `admin=0` 改成 `admin=1` 就冒充了管理员。这提醒我们：权限状态不能只放在可被用户随意修改的 Cookie 里，敏感判断必须在服务端完成。

---

## 截图

![Cookie](../imgs/lab5_cookie.png)

> 可以在这份 WP 中另加过程截图；检查时只看指定图片，额外图片不检查。
