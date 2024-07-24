# 简介

URL跳转漏洞（Open Redirect漏洞）指的是Web应用程序中的一种安全漏洞，攻击者可以利用这种漏洞将用户重定向到恶意网站。
攻击者可以通过构造一个特定的URL，将其伪装成合法的跳转链接，欺骗用户点击跳转链接，最终将用户重定向到恶意网站，从而实施钓鱼、欺诈等攻击行为。例如，攻击者可以伪造一个银行登录页面，让用户输入账号和密码，从而窃取用户的银行账号和密码。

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