#### Framework
We are using [Bootstrap](http://getbootstrap.com/components/) for all our webpages.  
Please add `<div th:replace="fragments/header :: header"/>` within your `<head> </head>` in any html file. The header fragments implements all the css and javascript Bootstrap files for more convenience.  
In Intellij you can download a Bootstrap 3 plugin for auto completion, which makes programming a lot easier and faster. ;)
#### Java template engine
In order to access the value of a java variable within a html page you need something like [Thymeleaf](http://www.thymeleaf.org/index.html).  
Please add `<html xmlns:th="http://www.thymeleaf.org">` above your `<head>` tag to use Thymeleaf in your html file.  
If you need help with it, check the official [Thymeleaf Spring Guide](http://www.thymeleaf.org/doc/tutorials/2.1/thymeleafspring.html).