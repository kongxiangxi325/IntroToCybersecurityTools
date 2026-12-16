# WP：目录遍历

> **CTFHub 路径**：技能树 → Web → 信息泄露 → 目录遍历
> **任务**：按题目页面提示找到 flag。
> **提示**：注意页面给出的路径和 URL；目录列表本身就是一种信息泄露。只在题目环境内点击和访问，不要使用扫描器扫描其他地址。
> **截图要求**：能看到题目环境地址（或题目名称）、你访问的目录/路径，以及最终的 flag。

---

## 题目信息

| 项目 | 内容 |
| --- | --- |
| 环境地址 | http://challenge-950ba84a49a12f7c.sandbox.ctfhub.com:10800/flag_in_here/4/1/flag.txt |
| Flag | ctfhub{c46b501d3e3392191fcc2f90} |

## 解题过程

打开题目首页后，`<h1>` 是“目录遍历”，页面里只有一个“点击开始寻找flag”的链接，指向 `flag_in_here/`。我进入 `/flag_in_here/`，看到的是 Apache 自动生成的目录索引页，里面列出了 `1/`、`2/`、`3/`、`4/` 四个子目录，没有任何隐藏入口。我按顺序进入这些子目录翻找，在 `4/` 下面还有一层 `1/`，进入 `/flag_in_here/4/1/` 后目录列表里出现 `flag.txt`。最后访问 `http://challenge-950ba84a49a12f7c.sandbox.ctfhub.com:10800/flag_in_here/4/1/flag.txt`，页面直接返回了 flag `ctfhub{c46b501d3e3392191fcc2f90}`。这道题不需要抓包改包，只是顺着服务器给出的目录列表一层层访问 URL 路径。

## 关键请求/响应

```http
GET /flag_in_here/4/1/ HTTP/1.1
Host: challenge-950ba84a49a12f7c.sandbox.ctfhub.com:10800

HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8

<title>Index of /flag_in_here/4/1</title>
...
<a href="flag.txt">flag.txt</a>

GET /flag_in_here/4/1/flag.txt HTTP/1.1
Host: challenge-950ba84a49a12f7c.sandbox.ctfhub.com:10800

HTTP/1.1 200 OK
Content-Type: text/plain; charset=UTF-8

ctfhub{c46b501d3e3392191fcc2f90}
```

本题不需要修改请求，只是在请求行的 URL 路径里逐层访问目录。

## 原理与复盘

这道题对应 HTTP 请求行中的 **URL 路径**，以及响应体中的 **目录列表页面**。Web 服务器（响应头里是 `Server: openresty`，目录页是 Apache 风格的 `Index of /...`）在目录没有默认首页且开启了目录索引时，会把目录下的文件名和子目录列在响应体里，等于把站点文件结构直接暴露给访问者。目录列表本身不是漏洞利用，但会让攻击者不费吹灰之力发现备份、源码和 `flag.txt` 这类本不该公开的文件，所以生产环境应关闭目录索引并避免把敏感文件放在 Web 根目录下。

---

## 截图

![目录遍历](../imgs/lab5_dir_traversal.png)

> 可以在这份 WP 中另加过程截图；检查时只看指定图片，额外图片不检查。
