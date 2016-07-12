什么是servlet

1. servlet是运行于服务器的java程序。
2.server 接收请求后创建一个servlet实例
3.server激活service方法，，然后将request response 作为参数传递给servlet
4.service() 方法获得关于request的信息，处理请求，访问其他资源，获得需要的信息
5.service() 方法使用response方法,将response传回server，最终到达客户端
6.更多的请求到来时，server不在调用servlet的init方法，而是只调用service()方法，并将request和response传递给这个方法，一般情况下只有一个servlet实例
7.在servlet中每个请求由一个轻量级的 Java 线程处理
8.servlet能够和web服务器交互，servlet线程之间可以共享数据，这样可以有数据库连接池之类的很容易实现


spring MVC 介绍  这篇文章非常好
http://www.admin10000.com/document/6436.html

sprint IOC 理解
http://www.cnblogs.com/xdp-gacl/p/4249939.html

mvc:interceptors   mvc拦截器
