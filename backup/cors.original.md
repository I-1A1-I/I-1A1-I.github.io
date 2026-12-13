1. #### CORS vulnerability with basic origin reflection

   ![image-20261214003305897](../content/posts/cors/01.png)

   进入题目登录后可以看到一个api key

   ![image-20261214003416067](../content/posts/cors/02.png)

   查看源码得知它的获取方式

   ![image-20261214003426533](../content/posts/cors/03.png)

   尝试访问发现其Access-Control-Allow-Credentials的属性为true，可以在跨域请求中携带cookie

   ![image-20261214003757068](../content/posts/cors/04.png)

   在攻击服务器中构建恶意网页

   ![image-20261214004100146](../content/posts/cors/05.png)

   将其发送给受害者，在日志中可以看到外带的数据

   ![image-20261214004205468](../content/posts/cors/06.png)

2. #### CORS vulnerability with trusted null origin

   ![image-20261214005052740](../content/posts/cors/07.png)

   登录后看到页面与上一题相同

   ![image-20261214005941746](../content/posts/cors/08.png)	![image-20261214010049904](../content/posts/cors/09.png)

   但使用相同payload攻击时无法生效

   ![image-20261214011228390](../content/posts/cors/10.png)

   观察流量中返回的包，发现在访问/accountDetails时返回包没有Access-Control-Allow-Origin，说明该接口不支持攻击网址跨域资源共享

   ![image-20261214011317490](../content/posts/cors/11.png)

   根据题目名的提示，使用iframe传输Origin为null的请求

   ![image-20261214011746072](../content/posts/cors/12.png)

   发送后，在日志中看到外带的数据

   ![image-20261214011835071](../content/posts/cors/13.png)

3. CORS vulnerability with trusted insecure protocols

   ![](../content/posts/cors/14.png)

   根据提示，可以得出需要找到注入js代码的子域，在查看库存的功能中找到一处xss注入

   ![image-20261214012635912](../content/posts/cors/15.png)

   将之前的payload编码后放入url中，并在恶意网页中使用js跳转到该url

   ![image-20261214013751401](../content/posts/cors/16.png)

   虽然在我的设备上可以成功，但发送给受害者后不会返回

   ![image-20261214013554026](../content/posts/cors/17.png)

   ![image-20261214013858298](../content/posts/cors/18.png)

   查阅资料后得知，由于现在的chrome将http协议自动升级为https协议，而由于安全证书没有覆盖到该子域，导致无法访问，这里使用官方给出的新payload

   ![image-20261214014516470](../content/posts/cors/19.png)

   利用浏览器导航中的PendingEntry竞态，先留下目标url的https访问失败的记录，再次访问时，同时利用创建的iframe回退将PendingEntry的值变为为back/forward，使得访问跳过了升级为https。将url调整为当前lab的网址并发送给受害者后，在日志中得到外带的数据

   ![image-20261214015749105](../content/posts/cors/20.png)

   