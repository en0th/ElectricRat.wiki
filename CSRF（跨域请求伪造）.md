# 简介

CSRF（跨站请求伪造）攻击可能会导致攻击者获得您提供给用户的登录凭据。在CSRF攻击中，攻击者通过欺骗受害者浏览器发起一个跨站请求，该请求利用了受害者当前的登录状态并向攻击者指定的URL发送了一个请求。
CSRF漏洞可以导致用户的账户被劫持，或者攻击者可以执行不被授权的操作，例如更改用户密码、删除数据等。
有朋友可能会问，为什么不再写一个关于CORS漏洞的，CORS（跨来源资源共享）和CSRF（跨站请求伪造）是两种完全不同的安全问题。
实际上，虽然这两个漏洞有共同点，但利用的场景不一样。其中CORS更多的是配合未授权API接口获取敏感信息等，而CSRF携带用户令牌（Cookie）能做的操作会比CORS更多。

# 攻略

## 1）CSRF(get)

> 考察： CSRF 攻击方式以及如何制作 CSRF POC

使用`admin/123456`登录。

![image-20240726161929302](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726161929302.png)

观察登录流量，发现有一个接口可以获取用户信息。

![image-20240726162054161](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726162054161.png)

右键选择复制为 CSRF PoC

![image-20240726162227124](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726162227124.png)

创建任意文件夹，在文件夹下创建`index.php`，粘贴复制的内容。

```
<html>
<body>
<form action="http://localhost:8889/ElectricRat/csrf/showInfo" method="GET" name="form1"  >
<input type="submit" value="Submit request" />
</form>
<script>history.pushState('', '', '/');</script>
</body>
</html>
```

粘贴完后，在目录打开CMD，输入命令`php -S 127.0.0.1:7111`

创建小型服务后，在**同一个游览器**下访问`http://127.0.0.1:7111/`

点击 Submit request

![image-20240726162448012](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726162448012.png)

成功访问了该接口获取了数据。

![image-20240726162510350](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726162510350.png)

主要是没有验证`Referer`和`origin`。

如果嫌弃上面步骤麻烦，也可以直接添加请求头：`Referer: http://127.0.0.1:7111/`

![image-20240726162611317](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726162611317.png)

## 2）CSRF(post)

> 考察：制作POST下的CSRF POC

登录后，在后台点击确认修改。

![image-20240726164215597](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726164215597.png)

观察提交的数据包。

![image-20240726164311429](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726164311429.png)

将`Referer`和`Origin`都替换成`http://127.0.0.1:7111`也能访问到接口。

![image-20240726164655537](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726164655537.png)

## 3）CSRF Token

> 考察：了解CSRF Token运作模式

登录后，在后台点击确认修改，观察流量数据包，发现会先获取`csrf_token`。

![image-20240726170314940](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726170314940.png)

发现修改个人信息时需要多提交一个`csrf_token`参数。

![image-20240726170454419](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726170454419.png)

尝试重发，发现可以CSRF Token没有起到一次请求一个CSRF Token的效果。

![image-20240726170552764](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726170552764.png)

尝试修改`Referer`和`Origin`发现没有校验，同上面一样的步骤制作POC即可。

![image-20240726170655052](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726170655052.png)

# 开发思路

常见防御CSRF的手段：

1. 验证来源站点，服务器端对每个请求进行来源站点验证，只允许来自指定站点的请求通过。
2. 添加token验证，在请求参数或者HTTP头中添加一个token，用于验证请求的合法性。

**验证来源站点**
一般使用referer和origin两种方式来验证。但是，referer易被篡改或者不可靠，而origin可以被使用者自由伪造，因此单独使用这种方式可能存在被绕过的风险。
在开发过程中并没针对这两个头进行限制，但做了用户登录状态校验。
代码来源：`com/pika/electricrat/csrf/dto/UserInfoServlet.java`

```
@Api({RequestMethodType.POST, RequestMethodType.GET})
public Map<?, ?> editInfo(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
    HashMap<String, Object> map = checkLogin(request, response);
    boolean isLogin = (boolean) map.get("loginStatus");

    HashMap<String, Object> data = new HashMap<>();
    data.put("loginStatus", isLogin);
    if (!isLogin) return data;
    String phone = request.getParameter("phone");
    String address = request.getParameter("address");
    UserEntity user = (UserEntity) map.get("user");
    data.put("updateStatus", uisi.updateByUserId(user.getId(),phone,address));
    return data;
}
```

**添加token验证**
需要保证token的随机性和复杂性，以避免被猜测或者攻击者伪造token。
这里跟暴力破解防御中的隐藏域验证码类似，都是通过接口获取到前端，请求时携带到后端进行校验。不过于之不同的是，暴力破解的token验证后会被销毁，而这里的我校验后并没有销毁。而 Session 设置了30分钟过期，也就是说你可以在30分钟内进行CSRF攻击。
代码来源：`com/pika/electricrat/csrf/dto/UserInfoServlet.java`

```
@Api({RequestMethodType.POST, RequestMethodType.GET})
public Map<?, ?> editInfoWithToken(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
    String token = request.getParameter("csrf_token");
    HttpSession session = request.getSession();
    String v_token = session.getAttribute("csrf_token") != null ? String.valueOf(session.getAttribute("csrf_token")) : null;
    HashMap<String, Boolean> data = new HashMap<>();
    if (token == null || !token.equals(v_token)){
        data.put("VerificationStatus", false);
        return data;
    }
    return editInfo(request,response);
}
```