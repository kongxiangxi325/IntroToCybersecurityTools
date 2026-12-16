# WP：PHPINFO

> **CTFHub 路径**：技能树 → Web → 信息泄露 → PHPINFO
> **任务**：在 phpinfo 页面中找到 flag，并观察它泄露了哪些信息。
> **提示**：phpinfo 会输出大量 PHP 和服务器配置。用浏览器的查找功能搜索关键字，同时留意页面暴露的路径、版本、环境变量等信息。
> **截图要求**：能看到 phpinfo 页面、你搜索/定位到的 flag，以及至少一处敏感信息。

---

## 题目信息

| 项目 | 内容 |
| --- | --- |
| 环境地址 | http://challenge-718c9431eae0c998.sandbox.ctfhub.com:10800/phpinfo.php |
| Flag | ctfhub{18bdf5acda500815f8b17701} |

## 解题过程

打开题目首页，页面只有一个“点击查看phpinfo”的按钮，指向 `phpinfo.php`。进入后是一张非常长的 phpinfo 输出表格，我先看页面顶部，看到 `PHP Version 7.3.14`、`System` 是 Debian 6.12 内核、`Server Software` 是 `Apache/2.4.38 (Debian)` 等大量环境信息。因为页面太长，我用浏览器的页面查找搜索 `flag`，最终定位到 **Environment** 区块中的一行 `FLAG`，它的值就是 `ctfhub{18bdf5acda500815f8b17701}`。页面同时还暴露了 `DOCUMENT_ROOT` 为 `/var/www/html/`、运行用户 `APACHE_RUN_USER` 为 `www-data`、`APACHE_LOG_DIR` 为 `/var/log/apache2` 等敏感配置。截图就停在 Environment 区块，能看到 FLAG 行和它周围的环境变量。

## 关键请求/响应

```http
GET /phpinfo.php HTTP/1.1
Host: challenge-718c9431eae0c998.sandbox.ctfhub.com:10800

HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
X-Powered-By: PHP/7.3.14

<h1>PHP Version 7.3.14</h1>
...
<tr><td class="e">APACHE_RUN_USER </td><td class="v">www-data </td></tr>
<tr><td class="e">APACHE_LOG_DIR </td><td class="v">/var/log/apache2 </td></tr>
<tr><td class="e">PWD </td><td class="v">/ </td></tr>
<tr><td class="e">FLAG </td><td class="v">ctfhub{18bdf5acda500815f8b17701} </td></tr>
...
<tr><td class="e">DOCUMENT_ROOT </td><td class="v">/var/www/html/ </td></tr>
```

## 原理与复盘

`phpinfo()` 是 PHP 的配置信息输出函数，页面会把 PHP 版本、已加载扩展、php.ini 配置、服务器变量、环境变量、绝对路径、运行用户等信息全部打印出来。这些信息对攻击者非常有用：版本号可以对应已知漏洞，绝对路径和日志目录有助于找上传/包含点，运行用户和内核信息有助于提权，而环境变量里甚至直接放着本题的 FLAG。生产环境应删除或限制访问 phpinfo 页面，更不能把敏感变量放在可被这类页面读取的环境中。

---

## 截图

![PHPINFO](../imgs/lab5_phpinfo.png)

> 可以在这份 WP 中另加过程截图；检查时只看指定图片，额外图片不检查。
