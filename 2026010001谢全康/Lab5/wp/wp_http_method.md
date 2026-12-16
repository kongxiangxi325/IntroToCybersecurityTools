# WP：请求方式

> **CTFHub 路径**：技能树 → Web → Web 前置技能 → HTTP 协议 → 请求方式
> **任务**：按题目要求使用指定的 HTTP 方法访问目标，拿到 flag。
> **提示**：浏览器地址栏默认发送 GET 请求。用 Burp Repeater 修改请求行中的方法，或者用 `curl -X` 复现。
> **截图要求**：优先使用 Burp Repeater，截图中要能看到修改后的请求行（方法 + 路径）和响应中的 flag；如果 Burp 无法启动，可以用 `curl -X` 的方法修改截图代替，并在 WP 中说明原因。只有浏览器普通 GET 访问不算完成。

---

## 题目信息

| 项目 | 内容 |
| --- | --- |
| 环境地址 | http://challenge-fd478cc6259afb2a.sandbox.ctfhub.com:10800/index.php |
| Flag | ctfhub{9025a5bd3be943cb5ea234b5} |

## 解题过程

访问环境根路径 `/` 会 302 跳到 `index.php`，页面提示 `HTTP Method is GET`，并且写着 `Use CTF**B Method, I will give you flag.`，Hint 还说明如果遇到 `HTTP Method Not Allowed` 应该请求 `index.php`，所以题目要求我们把请求行里的方法改成 `CTFHUB`。Kali 里装有 Burp Suite Community（2026.3.2），我启动后它停在首次运行的许可协议与项目初始化界面，需要一步步交互配置代理和 Repeater，在靶场有效时间内没能进入 Repeater 发起请求。于是按模板允许的替代方式，我在 Kali 终端用 `curl -v -X CTFHUB` 向 `index.php` 发请求，终端里能看到请求行变成了 `CTFHUB /index.php HTTP/1.1`，服务器返回 `200 OK`，响应体里是 `good job! ctfhub{9025a5bd3be943cb5ea234b5}`。普通 GET 请求只会得到题目提示文字，不会返回 flag。

## 关键请求/响应

```http
CTFHUB /index.php HTTP/1.1
Host: challenge-fd478cc6259afb2a.sandbox.ctfhub.com:10800
User-Agent: curl/8.20.0
Accept: */*

HTTP/1.1 200 OK
Server: openresty/1.21.4.2
X-Powered-By: PHP/5.6.40
Content-Type: text/html; charset=UTF-8

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8"/>
    <title>CTFHub HTTP Method</title>
</head>
<body>

good job! ctfhub{9025a5bd3be943cb5ea234b5}

</body>
</html>
```

## 原理与复盘

HTTP 请求行由三部分组成：**方法（Method）**、**请求目标（路径/URL）** 和 **HTTP 版本**，例如 `CTFHUB /index.php HTTP/1.1`。方法位于请求行的第一个位置，浏览器地址栏默认只会发 GET，但 HTTP 协议允许服务器扩展自己的方法；本题服务端按请求方法做分支判断，只对 `CTFHUB` 方法返回 flag。这也说明访问控制不能只看“是不是 GET/POST”，任何方法都可能被手工构造，curl、Burp 等工具都能直接修改请求行里的方法。

---

## 截图

![请求方式](../imgs/lab5_http_method.png)

> 可以在这份 WP 中另加过程截图；检查时只看指定图片，额外图片不检查。
