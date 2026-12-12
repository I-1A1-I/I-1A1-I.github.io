+++
title = "PortSwigger 反序列化 Labs 通关笔记"
date = 2026-12-13T00:25:00+08:00
draft = false
tags = ["反序列化", "PortSwigger", "Web安全"]
categories = ["渗透测试"]
summary = "PortSwigger Web Security Academy 反序列化 10 个实验的通关记录，覆盖 PHP/Java 对象注入、Apache Commons、PHAR polyglot 与自定义 gadget chain。"
ShowToc = true
TocOpen = false
+++
> 环境：Burp Suite Community Edition · 靶场：PortSwigger Web Security Academy ｜ 进度：9/10（Ruby lab 跳过）

## 写在前面

这是「PortSwigger 通关」系列的反序列化篇。

实验覆盖 PHP 和 Java 两类对象注入：从最简单的修改序列化字段，到 PHP magic method、Java CommonsCollections、自定义 gadget chain，最后把 PHAR 伪装成 JPEG，通过 `phar://` 触发反序列化。

第 7 题是 Ruby 反序列化，我暂时不会 Ruby，先跳过；其余 9 题按实验顺序整理。

## 实验清单

| # | 实验 | 状态 |
|---|------|------|
| 1 | Modifying serialized objects | ✅ |
| 2 | Modifying serialized data types | ✅ |
| 3 | Using application functionality to exploit insecure deserialization | ✅ |
| 4 | Arbitrary object injection in PHP | ✅ |
| 5 | Exploiting Java deserialization with Apache Commons | ✅ |
| 6 | Exploiting PHP deserialization with a pre-built gadget chain | ✅ |
| 7 | Exploiting Ruby deserialization using a documented gadget chain | ⏭️ 跳过 |
| 8 | Developing a custom gadget chain for Java deserialization | ✅ |
| 9 | Developing a custom gadget chain for PHP deserialization | ✅ |
| 10 | Using PHAR deserialization to deploy a custom gadget chain | ✅ |

---

## 1. Modifying serialized objects

![01.png](01.png)

题目说明注入点在 cookie 里。登录后使用 Burp 拦截请求，可以看到 cookie。

![02.png](02.png)

对 cookie 进行 Base64 解码后，可以看到 PHP 序列化对象。

![03.png](03.png)

把 `admin` 的值改成 `1`，也就是把布尔值从 false 改成 true，再重新编码放回 cookie。

![04.png](04.png)

刷新页面后出现管理员面板入口。

![05.png](05.png)

在浏览器里修改 cookie 后进入管理员面板，删除目标用户即可。

![06.png](06.png)

这题的关键是：服务端直接信任了客户端 cookie 里的序列化对象，没有做签名或完整性校验。

---

## 2. Modifying serialized data types

![07.png](07.png)

同样登录后查看 cookie，解码可以看到序列化数据。

![08.png](08.png)

题目要求利用 PHP 的松散比较。

把 `access_token` 的类型从字符串改成布尔值：

```text
b:1
```

![09.png](09.png)

替换 cookie 后，服务端在比较时把布尔值当成符合条件，进入管理员面板。

![10.png](10.png)

这题利用的是 PHP 类型 juggling：序列化数据里的类型由客户端控制，服务端又使用了 `==` 这类松散比较。

---

## 3. Using application functionality to exploit insecure deserialization

![11.png](11.png)

登录后可以看到修改邮箱和上传头像的页面。

![12.png](12.png)

不选择头像直接点击上传会报错，从报错信息可以判断后端语言、路径和文件操作方式，也能推断目标文件是：

```text
/home/carlos/morale.txt
```

![13.png](13.png)

点击删除账号并拦截请求，可以看到 cookie 里包含头像路径。

![14.png](14.png)

把头像路径改成目标文件路径。

![15.png](15.png)

放包后，删除账号的逻辑会调用删除头像文件的函数，最终删掉目标文件。

![16.png](16.png)

这题不是直接执行命令，而是滥用应用自身的文件删除功能：反序列化对象里的路径字段被控制，最终进入 `unlink()` 一类 sink。

---

## 4. Arbitrary object injection in PHP

![17.png](17.png)

在页面注释里找到线索。

![18.png](18.png)

根据提示在文件名后加 `~`，访问备份文件，看到源码。

![19.png](19.png)

源码里有一个 `CustomTemplate` 类，对象被回收时会删除 `lock_file_path` 指向的文件。

因此可以构造一个 `CustomTemplate` 对象，把 `lock_file_path` 设为：

```text
/home/carlos/morale.txt
```

![20.png](20.png)

把序列化后的对象放进 cookie，服务端反序列化后，在对象析构时触发删除。

![21.png](21.png)

这题的核心是 PHP 的 `__destruct()`：只要对象被回收，就会自动执行析构函数。

---

## 5. Exploiting Java deserialization with Apache Commons

![22.png](22.png)

登录后可以看到 cookie 是 Java 序列化数据。

![23.png](23.png)

使用 `ysoserial` 生成 CommonsCollections gadget 链的 payload。

![24.png](24.png)

![25.png](25.png)

把 payload 进行 URL 编码，替换 cookie 后发送请求。

![26.png](26.png)

服务端反序列化时触发 gadget 链，执行命令。

Java 反序列化的关键点：

```text
readObject()
  → 可控对象
  → CommonsCollections gadget
  → Runtime.exec()
```

---

## 6. Exploiting PHP deserialization with a pre-built gadget chain

![27.png](27.png)

登录后观察 cookie，可以看到一段 Base64 的 PHP 序列化数据，以及对应的 SHA1 签名。

![28.png](28.png)

![29.png](29.png)

在页面注释里找到 `phpinfo` 页面。

![30.png](30.png)

从 `phpinfo` 里找到签名用的密钥。

![31.png](31.png)

故意发送错误 cookie，可以看到框架版本是：

```text
Symfony 4.3.6
```

![32.png](32.png)

使用 `phpggc` 生成 Symfony 的预置 gadget chain。

![33.png](33.png)

![34.png](34.png)

把生成结果按题目要求的格式重新签名、拼回 cookie。

![35.png](35.png)

发送请求后触发反序列化并执行命令。

这题有两个点：

```text
1. 泄露 SECRET_KEY，才能伪造签名
2. 使用现成的 Symfony gadget chain
```

---

## 7. Exploiting Ruby deserialization using a documented gadget chain

这题暂时跳过。

原因是我还不会 Ruby，无法独立完成 `Marshal.load` 的 gadget 链分析。后面补上 Ruby 基础后再回来做。

---

## 8. Developing a custom gadget chain for Java deserialization

![36.png](36.png)

在页面备注里找到 `backup` 目录。

![37.png](37.png)

目录里有两个文件。

![38.png](38.png)

![39.png](39.png)

![40.png](40.png)

阅读源码后发现，`ProductTemplate` 在反序列化过程中会执行一条 SQL 查询，而且没有对输入做过滤。

在本地创建一个同包、同名的类。

![41.png](41.png)

构造一个 `id` 为 SQL 注入语句的对象，把序列化数据通过 cookie 传入。

![42.png](42.png)

![43.png](43.png)

这里的 SQL 查询可以用报错注入。

![44.png](44.png)

![45.png](45.png)

![46.png](46.png)

![47.png](47.png)

通过报错信息逐步获取数据库内容。

![48.png](48.png)

![49.png](49.png)

拿到管理员密码后登录管理员账号，删除 `carlos`。

![50.png](50.png)

这题的重点不是找现成 gadget，而是：

```text
源码审计 → 找到反序列化入口
→ 找到可控字段
→ 构造同包同名类
→ 生成恶意序列化对象
```

---

## 9. Developing a custom gadget chain for PHP deserialization

![51.png](51.png)

在页面注释里找到源码文件路径。

![52.png](52.png)

![53.png](53.png)

源码里的 `DefaultMap` 类调用了 `call_user_func`，可以用来执行任意函数。

构造恶意的序列化对象，让反序列化过程最终进入 `call_user_func`。

![54.png](54.png)

![55.png](55.png)

![56.png](56.png)

把序列化数据放进 cookie 或对应参数，发送请求后触发命令执行。

这题的核心是：

```text
可控属性
  → __get / __toString / __destruct
  → call_user_func()
  → 任意函数调用
```

---

## 10. Using PHAR deserialization to deploy a custom gadget chain

![57.png](57.png)

登录后看到头像上传功能，测试发现只接受 JPG 文件。

![58.png](58.png)

头像的显示通过 `/cgi-bin/avatar.php` 完成。

![59.png](59.png)

在 `/cgi-bin/` 下找到多个文件，其中 `CustomTemplate.php~` 和 `Blog.php~` 可以看到源码。

![60.png](60.png)

![61.png](61.png)

![62.png](62.png)

源码里的关键逻辑：

```php
class Blog {
    public $user;
    public $desc;
    private $twig;

    public function __toString() {
        return $this->twig->render('index', ['user' => $this->user]);
    }

    public function __wakeup() {
        $loader = new Twig_Loader_Array([
            'index' => $this->desc,
        ]);
        $this->twig = new Twig_Environment($loader);
    }
}

class CustomTemplate {
    private $template_file_path;

    private function lockFilePath() {
        return 'templates/' . $this->template_file_path . '.lock';
    }

    public function __destruct() {
        @unlink($this->lockFilePath());
    }
}
```

`Blog::__toString()` 会把 `desc` 当作 Twig 模板渲染；`CustomTemplate::__destruct()` 会拼接 `template_file_path`，如果它是对象，就会触发该对象的 `__toString()`。

因此可以构造：

```text
CustomTemplate
  └─ template_file_path = Blog
        ├─ user = pwned
        └─ desc = Twig SSTI payload
```

Twig payload：

```twig
{{_self.env.registerUndefinedFilterCallback("exec")}}
{{_self.env.getFilter("rm /home/carlos/morale.txt")}}
```

使用 [phar-jpg-polyglot](https://github.com/kunte0/phar-jpg-polyglot) 把对象链写进 PHAR metadata，再拼成合法 JPEG。

![63.png](63.png)

![64.png](64.png)

上传生成的 polyglot 图片。

![65.png](65.png)

通过 `phar://` 访问上传文件，触发 PHAR metadata 反序列化。

![66.png](66.png)

完整触发链：

```text
phar:// 文件操作
  → PHAR metadata 反序列化
  → CustomTemplate + Blog
  → CustomTemplate::__destruct()
  → lockFilePath() 拼接 Blog 对象
  → Blog::__toString()
  → Twig render(desc)
  → SSTI
  → exec("rm /home/carlos/morale.txt")
```

这道题把两个知识点串起来了：

```text
PHAR 反序列化：不一定有 unserialize()
Twig SSTI：模板字符串可以变成代码执行
```

---

## 小结

反序列化 labs 做下来，常见的入口可以归成几类：

```text
1. Cookie / 参数里直接出现序列化数据
2. 服务端反序列化后调用 __wakeup / __destruct / __toString
3. 预置 gadget chain（CommonsCollections、Symfony）
4. 自定义 gadget chain（需要审计源码）
5. PHAR metadata 触发反序列化（phar://）
```

修复思路也基本一致：

```text
不要反序列化不可信输入
对 cookie 做签名和完整性校验
不要信任序列化对象里的类型和路径
限制危险函数和文件操作
```
