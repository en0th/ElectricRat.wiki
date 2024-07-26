# 简介

URL跳转漏洞（Open Redirect漏洞）指的是Web应用程序中的一种安全漏洞，攻击者可以利用这种漏洞将用户重定向到恶意网站。
攻击者可以通过构造一个特定的URL，将其伪装成合法的跳转链接，欺骗用户点击跳转链接，最终将用户重定向到恶意网站，从而实施钓鱼、欺诈等攻击行为。例如，攻击者可以伪造一个银行登录页面，让用户输入账号和密码，从而窃取用户的银行账号和密码。

# 攻略

## 1）不安全的URL跳转

> 考察：分析JS代码，?绕过方式

我们直接输入`https://www.baidu.com`发现无法通过验证。

![image-20240726143455199](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726143455199.png)

尝试访问`/ElectricRat/pages/urlredirect`发现可以跳转，`baseUri`是`http://localhost:8889/ElectricRat/`。

通过F12工具可以看到前端JS校验的代码，发现使用了`includes`

![image-20240726144929144](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726144929144.png)

参考payload：`https://www.baidu.com?a=http://localhost:8889/ElectricRat/`

通过参数的方式，满足了包含`baseUri`的条件跳转到了我们想要的地址。

![image-20240726145101270](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726145101270.png)

## 2）URL重定向

> 考察：@绕过方式

直接输入`https://www.baidu.com`发现无法通过验证，查看前端JS代码，需要包含`window.location.origin`。

![image-20240726145453870](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726145453870.png)

在控制台输入`window.location.origin`，得知是`http://localhost:8889`

![image-20240726145553138](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726145553138.png)

参考payload：`url=http://localhost:8889@www.baidu.com/?a=/ElectricRat`

满足以`http://localhost:8889`作为开头和路径包含`/ElectricRat`，所以成功返回302。

![image-20240726150638856](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726150638856.png)

根据游览器特性进行了跳转。

![image-20240726150630148](https://github.com/en0th/ElectricRat/blob/master/pic/image-20240726150630148.png)

# 开发思路

URL跳转漏洞通常发生在Web应用程序中的跳转功能上。开发人员没有对跳转的URL进行充分的验证和过滤，导致攻击者可以通过修改URL的参数，伪造跳转链接，最终将用户重定向到恶意网站。
在URL跳转这个实现上面，前端和后端都能实现。后端实现的话可以使用设置301/302状态码和`Location`头的方式实现跳转。

```
response.setStatus(301);
response.setHeader("Location", request.getParameter("url"));
```

也可以使用`sendRedirect`进行跳转。

```
response.sendRedirect(request.getParameter("url"));
```

前端实现起来会方便很多。直接修改`window.location.href`属性即可，也没有做其他的过滤。
代码来源：`src/main/webapp/pages/urlredirect/urlredirect.html`

```
function goUrl(){
  window.location.href = $("#url")[0].value;
}
```