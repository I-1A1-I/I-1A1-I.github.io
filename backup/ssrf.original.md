1. #### Basic SSRF against the local server

   ![image-20261215034206424](../content/posts/ssrf/01.png)

   题目要求使用ssrf删除指定用户，且给出了接口的地址，所以需要在网站上找到可控的访问网址的注入点。根据题目提示在查看商品库存中找到可控的访问

   ![image-20261215035521573](../content/posts/ssrf/02.png)

   将网址改为题目给出的接口后成功访问

   ![image-20261215035646567](../content/posts/ssrf/03.png)

   从返回中获得删除指令的url，再次使用该注入点访问，即可删除

   ![image-20261215035839429](../content/posts/ssrf/04.png)

2. #### Basic SSRF against another back-end system

   ![image-20261215040102448](../content/posts/ssrf/05.png)

   这一题与前一题类似，但没有直接给出接口，拦截查询指令后发送至Intruder模块

   ![image-20261215040420730](../content/posts/ssrf/06.png)

   设置payload后开始爆破

   ![image-20261215042504772](../content/posts/ssrf/07.png)

   在结果中通过返回长度和状态码获得正确的网址

   ![image-20261215042536940](../content/posts/ssrf/08.png)

   利用获得的删除接口和注入点，删除用户

   ![image-20261215042726381](../content/posts/ssrf/09.png)

3. #### Blind SSRF with out-of-band detection

   需要pro跳过

4. #### SSRF with blacklist-based input filter

   ![image-20261215042955574](../content/posts/ssrf/10.png)

   与之前类似，尝试通过库存查询接口访问http://localhost/admin，但被拦下

   ![image-20261215043902235](../content/posts/ssrf/11.png)

   多次尝试后发现，其只对小写做了过滤，将其改为大写即可绕过

   ![image-20261215044353365](../content/posts/ssrf/12.png)

   ![image-20261215044317496](../content/posts/ssrf/13.png)

5. #### SSRF with filter bypass via open redirection vulnerability

   ![image-20261215044544980](../content/posts/ssrf/14.png)

   尝试使用库存查询接口访问http://192.168.0.12:8080/admin发现被访问网址被限制

   ![image-20261215045013746](../content/posts/ssrf/15.png)

   发现/product/nextProduct会跳转到其get参数中，所以使用查询接口访问会跳转到管理员页面的下一个产品链接，即可访问管理员页面

   ![image-20261215050228821](../content/posts/ssrf/16.png)

   ![image-20261215050352657](../content/posts/ssrf/17.png)

6. #### Blind SSRF with Shellshock exploitation

   需要pro跳过

7. #### SSRF with whitelist-based input filter

   ![image-20261215051016751](../content/posts/ssrf/18.png)

   多次尝试后始终无法成功，查询后发现，这题是采用了特殊的URL过滤/拼接逻辑，这里不做解析，仅翻译官方的解法

   ![image-20261215051817220](../content/posts/ssrf/19.png)

   1. 查看一个商品，点击"Check stock"，拦截该请求，并转发到Repeater模块
   2. 改变参数`stockApi`里的URL为`http://127.0.0.1`并观察到该应用解析了URL，提取了主机名，并于白名单做对比
   3. 改变URL为`http://username@stock.weliketoshop.net/`观察到它被接受了，说明该URL解析器支持嵌入式凭据
   4. 在username后添加`#`发现URL被拒绝了
   5. 对`#`进行2次URL编码变为`%2523`并观察到非常可疑的"Internal Server Error"回应，说明服务器或许尝试连接"username"
   6. 改变URL为`http://localhost:80%2523@stock.weliketoshop.net/admin/delete?username=carlos`，以进入管理员接口并删除目标用户

