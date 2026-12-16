# WP：302 跳转

> **CTFHub 路径**：技能树 → Web → Web 前置技能 → HTTP 协议 → 302 跳转
> **任务**：观察 302 重定向，按题目提示找到 flag。
> **提示**：浏览器通常会自动跟随 302，所以你可能只看到最终页面。打开 DevTools 的 Network 面板（勾选 Preserve log）或 Burp，查看原始响应中的 `302` 状态码和 `Location` 响应头。
> **截图要求**：能看到 302 状态码和/或 `Location` 响应头，以及最终的 flag。只截最终页面、没有 302 证据的截图不合格。

---

## 题目信息

| 项目 | 内容 |
| --- | --- |
| 环境地址 | http://challenge-ba9a208a4f1e9017.sandbox.ctfhub.com:10800/index.php |
| Flag | ctfhub{ed36cbc97a4c237fb8cd72fa} |

## 解题过程

浏览器打开环境根路径，页面显示 `No Flag here!`，下面有一个 `Give me Flag` 链接指向 `index.php`。我点击该链接后，浏览器自动跟随跳转，最后停留在同样写着 `No Flag here!` 的 `index.html` 页面，看不到中间的跳转过程。为了看到原始响应，我在 Kali 终端用 `curl -i` 请求 `/index.php`（curl 默认不跟随重定向），响应行是 `HTTP/1.1 302 Moved Temporarily`，并带有 `Location: /index.html` 响应头，同时 302 响应体里直接写着 `ctfhub{ed36cbc97a4c237fb8cd72fa}`。再单独访问 `/index.html` 返回 200，但内容只有 `No Flag here!`，说明 flag 只在第一次 302 的响应体里。截图就是 Kali 终端里 `curl -i .../index.php` 的完整输出。

## 关键请求/响应

```http
GET /index.php HTTP/1.1
Host: challenge-ba9a208a4f1e9017.sandbox.ctfhub.com:10800

HTTP/1.1 302 Moved Temporarily
Server: openresty/1.21.4.2
Content-Type: text/html; charset=UTF-8
Location: /index.html
X-Powered-By: PHP/5.6.40

ctfhub{ed36cbc97a4c237fb8cd72fa}
```

访问 `Location` 指向的地址则是另一个响应：

```http
GET /index.html HTTP/1.1
Host: challenge-ba9a208a4f1e9017.sandbox.ctfhub.com:10800

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8

<html>
	<head><title>No Flag here!</title></head>
	<body><center><h1>No Flag here!</h1>
	<a href="index.php">Give me Flag</a></center></body>
</html>
```

## 原理与复盘

`302 Found`（Moved Temporarily）是临时重定向：服务器在状态行返回 302，并用 `Location` 响应头告诉浏览器新地址，浏览器收到后会自动发起第二次请求，所以只看最终页面会以为直接到了 `index.html`，这也是需要 `curl -i`（不跟随）或 DevTools 勾选 Preserve log 才能看到原始 302 的原因。相比之下 `200 OK` 表示请求成功、响应体就是最终内容；本题真正的 flag 藏在 302 响应的响应体里，而不是跳转后的 200 页面里，说明状态码、响应头和响应体要一起看。

---

## 截图

![302 跳转](../imgs/lab5_redirect_302.png)

> 可以在这份 WP 中另加过程截图；检查时只看指定图片，额外图片不检查。
