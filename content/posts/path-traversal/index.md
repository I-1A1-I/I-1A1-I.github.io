+++
title = "PortSwigger Path Traversal Labs 通关笔记"
date = 2026-12-16T23:40:00+08:00
draft = false
tags = ["PortSwigger", "Path Traversal", "Web安全"]
categories = ["渗透测试"]
summary = "PortSwigger 路径穿越 6 个 Lab 通关记录：简单路径穿越、绝对路径绕过、非递归过滤、双重 URL 编码、起始路径校验和空字节扩展名绕过。"
ShowToc = true
TocOpen = false
+++

> 环境：Burp Suite Community Edition · 靶场：PortSwigger Web Security Academy ｜ 进度：6 个 Lab 全部完成

## 写在前面

这篇记录 PortSwigger **Path Traversal（路径穿越）** 主题的 6 个 Lab。题目都通过图片显示接口读取文件，目标是读取 `/etc/passwd`。核心是观察 `filename` 参数如何处理路径，再针对不同过滤方式构造 `../` 的绕过形式。

## 实验清单

| # | 实验 | 状态 |
|---|------|------|
| 1 | File path traversal, simple case | ✅ |
| 2 | File path traversal, traversal sequences blocked with absolute path bypass | ✅ |
| 3 | File path traversal, traversal sequences stripped non-recursively | ✅ |
| 4 | File path traversal, traversal sequences stripped with superfluous URL-decode | ✅ |
| 5 | File path traversal, validation of start of path | ✅ |
| 6 | File path traversal, validation of file extension with null byte bypass | ✅ |

---

## 1. File path traversal, simple case

![01.png](01.png)

题目说明产品图片显示功能存在路径穿越漏洞，需要读取 `/etc/passwd`。

![02.png](02.png)

任意查看一张商品图片，可以看到请求使用 `filename` 参数传入文件名。

尝试将参数改成多级 `../` 的路径读取 `/etc/passwd`，页面显示为出错的图片。

![03.png](03.png)

不过在 Burp Suite 的流量历史中，可以看到响应内容实际上已经返回了 `/etc/passwd`。

![04.png](04.png)

继续测试目录深度：

- `../../../etc/passwd` 返回 200；
- `../../etc/passwd` 返回 400。

说明当前图片目录的深度为 3。

![05.png](05.png)

![06.png](06.png)

## 2. File path traversal, traversal sequences blocked with absolute path bypass

![07.png](07.png)

题目会拦截 `../` 序列，但服务端对输入路径的处理仍然允许使用绝对路径。

![08.png](08.png)

根据题干，直接在 `filename` 中传入 `/etc/passwd`，成功读取文件内容。

## 3. File path traversal, traversal sequences stripped non-recursively

![09.png](09.png)

这一题会对用户输入中的 `../` 序列做处理。测试发现服务端会将其替换为空，但只进行一次匹配。

![10.png](10.png)

![11.png](11.png)

因此可以构造 `....//....//....//etc/passwd`：经过一次替换后，`....//` 中仍然会留下 `../`，最终恢复为可用的目录穿越路径。

![12.png](12.png)

成功访问 `/etc/passwd`。

## 4. File path traversal, traversal sequences stripped with superfluous URL-decode

![13.png](13.png)

题目会拦截目录穿越序列，但在这之后还会进行一处 URL 解码。可以利用这个额外的解码步骤绕过。

![14.png](14.png)

在 Burp Suite 中对 `../` 做两次 URL 编码：第一次编码后，前端或过滤层看到的不是明文 `../`；后续 URL 解码会再还原一次，最终变成可用的目录穿越序列。

成功读取目标文件。

![15.png](15.png)

## 5. File path traversal, validation of start of path

![16.png](16.png)

题目传入的是完整文件路径，并且会校验路径必须以指定目录开头。

![17.png](17.png)

正常图片的路径是 `/var/www/images/7.jpg`。

![18.png](18.png)

直接传入 `/etc/passwd` 会被校验拦截。

![19.png](19.png)

所以从合法前缀 `/var/www/images/` 开始，再使用目录穿越退回根目录：`/var/www/images/../../../etc/passwd`。

成功读取 `/etc/passwd`。

## 6. File path traversal, validation of file extension with null byte bypass

![20.png](20.png)

这一题只允许使用特定后缀的文件。直接传入 `../../../etc/passwd` 会因为缺少允许的扩展名而被拒绝。

![21.png](21.png)

在文件名后添加 `%00.jpg`，构造 `../../../etc/passwd%00.jpg`。利用空字节截断，让扩展名校验看到 `.jpg`，而实际读取时在空字节处截断，成功读取到文件。

![22.png](22.png)
