#### Framework
We are using [Foundation](http://foundation.zurb.com/sites/docs/grid.html) for all our webpages.  
Please add `<div th:replace="fragments/navbar :: loggedIn"></div>` within your `<head> </head>` in any html file. The header fragment implements all the Foundation css and javascript files for more convenience.  
#### Java template engine
In order to access the value of a java variable within a html page you need something like [Thymeleaf](http://www.thymeleaf.org/index.html).  
Please add `<html xmlns:th="http://www.thymeleaf.org">` above your `<head>` tag to use Thymeleaf in your html file.  
If you need help with it, check the official [Thymeleaf Spring Guide](http://www.thymeleaf.org/doc/tutorials/2.1/thymeleafspring.html).
#### Icon set
We are using Font Awesome for icons. Please check [this site](http://fontawesome.io/examples/) to get the hang of it. 
You can browse all the icons [here](http://fontawesome.io/icons/).