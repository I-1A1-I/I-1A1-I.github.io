+++
title = "PortSwigger Upload Labs 通关笔记"
date = 2026-12-16T06:15:00+08:00
draft = false
tags = ["PortSwigger", "Upload", "Web安全"]
categories = ["渗透测试"]
summary = "PortSwigger 文件上传 7 个 Lab 通关记录：Web shell 上传、Content-Type 绕过、路径穿越、.htaccess、空字节扩展名、图片马和条件竞争。"
ShowToc = true
TocOpen = false
+++

> 环境：Burp Suite Community Edition · 靶场：PortSwigger Web Security Academy ｜ 进度：7 个 Lab 全部完成

## 写在前面

这篇记录 PortSwigger **文件上传（Upload）** 主题的 7 个 Lab。核心目标是让服务器把上传的 PHP 文件当作脚本执行，再读取 `/home/carlos/secret`。题目从最直接的上传执行开始，逐步加入 Content-Type、路径、扩展名、文件内容校验和条件竞争等限制。

## 实验清单

| # | 实验 | 状态 |
|---|------|------|
| 1 | Remote code execution via web shell upload | ✅ |
| 2 | Web shell upload via Content-Type restriction bypass | ✅ |
| 3 | Web shell upload via path traversal | ✅ |
| 4 | Web shell upload via extension blacklist bypass | ✅ |
| 5 | Web shell upload via obfuscated file extension | ✅ |
| 6 | Remote code execution via polyglot web shell upload | ✅ |
| 7 | Web shell upload via race condition | ✅ |

---

## 1. Remote code execution via web shell upload

![01.png](01.png)

题目要求上传一个 PHP web shell，读取 `/home/carlos/secret`；这一题对上传文件不做额外校验。

![02.png](02.png)

登录后发现头像上传功能。

![03.png](03.png)

根据题目要求构建 `test.php`，内容读取 `/home/carlos/secret`。

![04.png](04.png)

通过头像功能上传该文件。

![05.png](05.png)

上传后的文件位于 `/files/avatars/test.php`，访问后得到 secret。

## 2. Web shell upload via Content-Type restriction bypass

![06.png](06.png)

题目要求上传 PHP web shell，但服务端依赖请求中的 `Content-Type` 判断文件类型。

![07.png](07.png)

登录后页面与第 1 题相同，仍有头像上传功能。

![08.png](08.png)

尝试直接上传 PHP 文件，被服务端拦截。

![09.png](09.png)

在 Burp Suite 中拦截上传请求，将 `Content-Type` 改为 `image/jpeg`。

![10.png](10.png)

放行请求后上传成功。

![11.png](11.png)

访问 `/files/avatars/test.php` 获取 secret。

## 3. Web shell upload via path traversal

![12.png](12.png)

题目说明上传目录禁止执行用户文件，需要利用另一个漏洞绕过这个限制。

![13.png](13.png)

上传 `test.php` 后直接访问，发现 PHP 没有被解析，页面直接显示了源码。

![14.png](14.png)

结合题目要求使用路径穿越。在 Burp Suite 中拦截请求，把文件名改为 `../test.php`。

![15.png](15.png)

这次上传成功，但文件仍然保存在 `avatars/test.php`，没有穿出目标目录。

![16.png](16.png)

再对文件名中的 `../` 做 URL 编码，改成 `%2e%2e%2ftest.php`。

![17.png](17.png)

放行后目录穿越成功，响应显示文件被保存到了 `avatars/../test.php`。

![18.png](18.png)

访问 `/files/test.php` 后读取到 secret。

## 4. Web shell upload via extension blacklist bypass

![19.png](19.png)

题目说明黑名单配置存在缺陷，需要尝试绕过扩展名限制。

![20.png](20.png)

直接上传 PHP 文件被拦截。

![21.png](21.png)

尝试上传 `test.123` 后发现可以成功，说明服务端黑名单只拦截了指定后缀，而不是所有可执行内容。

![22.png](22.png)

结合题目提示生成并上传 `.htaccess` 文件，通过 `AddType application/x-httpd-php .123` 将 `.123` 后缀按 PHP 解析。

![23.png](23.png)

`.htaccess` 上传成功。

![24.png](24.png)

再访问之前上传的 `test.123`，成功解析并读取到 secret。

## 5. Web shell upload via obfuscated file extension

![25.png](25.png)

题目说明扩展名黑名单可以通过混淆方式绕过。

![26.png](26.png)

尝试上传 PHP 文件，发现被拦截。

![27.png](27.png)

结合题目提示，在 Burp Suite 中将文件名改为 `test.php%00.jpg`，利用空字节截断绕过扩展名校验。

![28.png](28.png)

文件上传成功，服务端实际保存为 `avatars/test.php`。

![29.png](29.png)

访问 `/files/avatars/test.php` 读取到 secret。

## 6. Remote code execution via polyglot web shell upload

![30.png](30.png)

题目说明服务端会检查文件内容，只接受真正的图片，但仍然可能上传并执行服务端代码。

![31.png](31.png)

尝试上传 PHP 文件时返回 `Error: file is not a valid image`，说明服务端在检查文件内容。

![32.png](32.png)

结合返回信息和题目要求，上传一张真实的 PNG 图片，在图片内容中插入 PHP payload，并把文件后缀改为 `.php`。构造出的文件是 `avatar_184blank.php`。

![33.png](33.png)

上传成功。

![34.png](34.png)

访问 `/files/avatars/avatar_184blank.php`，读取到 secret。

## 7. Web shell upload via race condition

![35.png](35.png)

结合题目和提示，这题需要利用条件竞争。题目给出的代码会先把上传文件通过 `move_uploaded_file` 移动到 `avatars/test.php`，之后才执行 `checkViruses` 和 `checkFileType` 检查；如果校验失败，才调用 `unlink` 删除文件。

因此竞争窗口不是“重命名前”，而是**文件已经移动到 Web 可访问目录之后、检查并删除之前**。只要在这个窗口内访问 `avatars/test.php`，就有机会读到 payload 输出。

为了便于重复尝试，使用一个不断请求目标路径的脚本。

![36.png](36.png)

脚本参数说明如上。实际使用时，以 `--interval 0.1` 持续请求上传后的路径：

![37.png](37.png)

同时多次上传文件，直到脚本成功读取到内容并停止：

![38.png](38.png)

脚本读到内容后停止请求，其他请求随即返回 404，说明文件已经被校验代码删除。
