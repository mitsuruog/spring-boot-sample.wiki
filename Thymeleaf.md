# Thymeleaf

### Thymeleafのテンプレートのパスが間違い

Thymeleafのテンプレートのパスが間違っていると、次のようなエラーが出る。

```
org.thymeleaf.exceptions.TemplateInputException: Error resolving template "loginForm", template might not exist or might not be accessible by any of the configured Template Resolvers
  org.thymeleaf.TemplateRepository.getTemplate(TemplateRepository.java:246)
  org.thymeleaf.TemplateEngine.process(TemplateEngine.java:1104)
  org.thymeleaf.TemplateEngine.process(TemplateEngine.java:1060)
  org.thymeleaf.TemplateEngine.process(TemplateEngine.java:1011)
  org.thymeleaf.spring4.view.ThymeleafView.renderFragment(ThymeleafView.java:335)
  org.thymeleaf.spring4.view.ThymeleafView.render(ThymeleafView.java:190)
  org.springframework.web.servlet.DispatcherServlet.render(DispatcherServlet.java:1228)
  org.springframework.web.servlet.DispatcherServlet.processDispatchResult(DispatcherServlet.java:1011)
  org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:955)
  org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:877)
  org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:966)
  org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:857)
  javax.servlet.http.HttpServlet.service(HttpServlet.java:618)
  org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:842)
  javax.servlet.http.HttpServlet.service(HttpServlet.java:725)
  org.apache.tomcat.websocket.server.WsFilter.doFilter(WsFilter.java:52)
```