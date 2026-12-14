+++
title = "PortSwigger SSRF Labs 通关笔记"
date = 2026-12-15T05:25:00+08:00
draft = false
tags = ["PortSwigger", "SSRF", "Web安全"]
categories = ["渗透测试"]
summary = "PortSwigger SSRF 4 个 Lab 独立完成记录 + 第 7 题官方解法：本地服务器访问、内网网段扫描、黑名单大小写绕过、开放重定向绕过；2 个需要 Burp Pro 的 Lab 跳过。"
ShowToc = true
TocOpen = false
+++

> 环境：Burp Suite Community Edition · 靶场：PortSwigger Web Security Academy ｜ 进度：4 个独立完成，2 个需 Burp Pro 跳过；第 7 题参考官方解法

## 写在前面

这篇记录 PortSwigger **SSRF** 主题的 Lab。核心都是让服务器代替我们去访问它本地的接口或内网服务：题目里的库存查询功能通过 `stockApi` 参数请求 URL，我们要利用这个参数访问 `localhost` 或内网管理接口，最终删除用户 `carlos`。

第 3 题和第 6 题需要 Burp Pro 的 Collaborator，Community 版直接跳过。第 7 题多次尝试没有独立打通，只记录官方解法。

## 实验清单

| # | 实验 | 状态 |
|---|------|------|
| 1 | Basic SSRF against the local server | ✅ |
| 2 | Basic SSRF against another back-end system | ✅ |
| 3 | Blind SSRF with out-of-band detection | ⏭️ 需 Burp Pro |
| 4 | SSRF with blacklist-based input filter | ✅ |
| 5 | SSRF with filter bypass via open redirection vulnerability | ✅ |
| 6 | Blind SSRF with Shellshock exploitation | ⏭️ 需 Burp Pro |
| 7 | SSRF with whitelist-based input filter | ⚠️ 参考官方解法 |

---

## 1. Basic SSRF against the local server

![01.png](01.png)

题目要求使用 SSRF 删除指定用户，并直接给出了管理接口地址，所以需要先在网站上找到可以控制访问 URL 的注入点。根据提示，在查看商品库存的功能里找到了可控的访问入口。

![02.png](02.png)

点击 **Check stock**，拦截请求后可以看到 `stockApi` 参数。

把 `stockApi` 改为题目给出的接口 `http://localhost/admin`，放包后成功访问管理员页面：

![03.png](03.png)

从返回页面中得到删除用户的 URL，再让 `stockApi` 访问这个地址，即可删除：

![04.png](04.png)

这里的删除地址是 `/admin/delete?username=carlos`。

## 2. Basic SSRF against another back-end system

![05.png](05.png)

这一题和上一题类似，但目标换成了内网后端，题目需要访问 `192.168.0.x:8080` 的管理接口，没有直接给出完整的接口地址。

先拦截查询库存的请求，再把它发送到 Intruder：

![06.png](06.png)

设置 `stockApi` 的 payload，对 IP 最后一段进行爆破：

![07.png](07.png)

在结果中通过状态码和返回长度判断，`122` 返回 `200`，响应长度也与大量 `500` 不同，得到正确的后端地址 `192.168.0.122:8080/admin`：

![08.png](08.png)

利用这个地址访问删除接口：

![09.png](09.png)

最后的请求是 `http://192.168.0.122:8080/admin/delete?username=carlos`。

## 3. Blind SSRF with out-of-band detection

这题需要 Burp Pro 的 Collaborator 做带外检测，Community 版跳过。

## 4. SSRF with blacklist-based input filter

![10.png](10.png)

还是从库存查询的 `stockApi` 参数入手，尝试访问 `http://localhost/admin`，但被拦下来了：

![11.png](11.png)

多次尝试后发现，黑名单只过滤了小写形式的 `localhost` 和 `admin`。把 `localhost` 的最后一个字母改成大写 `T`，同时把 `admin` 改成 `Admin`，也就是 `http://localhosT/Admin`，就返回了管理员页面：

![12.png](12.png)

接着把请求改成 `http://localhosT/Admin/Delete?username=carlos`，返回 `302`，用户删除成功：

![13.png](13.png)

这题的关键是过滤规则只处理了小写，黑名单实现不严谨。

## 5. SSRF with filter bypass via open redirection vulnerability

![14.png](14.png)

题目要求通过 SSRF 访问 `http://192.168.0.12:8080/admin` 并删除 `carlos`。直接把它放进 `stockApi` 会被限制：

![15.png](15.png)

观察后发现，`/product/nextProduct` 会根据 `path` 参数跳转，存在开放重定向。于是让 `stockApi` 先访问本地应用的 `nextProduct`，再通过 `path` 跳到内部管理页面：`/product/nextProduct?currentProductId=1&path=http://192.168.0.12:8080/admin`。

在表单里需要把这段 URL 编码后放进 `stockApi`，请求后页面返回管理员界面：

![16.png](16.png)

最后把 `path` 换成删除接口，删除成功：

![17.png](17.png)

## 6. Blind SSRF with Shellshock exploitation

这题需要 Burp Pro 的 Collaborator 和 Shellshock 利用，Community 版跳过。

## 7. SSRF with whitelist-based input filter

![18.png](18.png)

多次尝试后始终无法成功。查询后发现，这题使用了特殊的 URL 过滤/拼接逻辑，这里不做解析，仅翻译官方解法。

![19.png](19.png)

1. 查看一个商品，点击 **Check stock**，拦截该请求，并转发到 Repeater。
2. 把 `stockApi` 参数里的 URL 改为 `http://127.0.0.1`，观察到应用解析了 URL、提取了主机名，并与白名单做对比。
3. 把 URL 改为 `http://username@stock.weliketoshop.net/`，观察到它被接受，说明 URL 解析器支持嵌入式凭据。
4. 在 `username` 后添加 `#`，发现 URL 被拒绝。
5. 对 `#` 进行 2 次 URL 编码，变为 `%2523`，观察到非常可疑的 “Internal Server Error” 响应，说明服务器或许尝试连接 `username`。
6. 把 URL 改为 `http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos`，以进入管理员接口并删除目标用户。
