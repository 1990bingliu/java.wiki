### 大白话Servlet
Servlet是就是个java接口（真的是代码层面上的接口哦，可以直接用java类继承哦），继承了这个接口之后有什么用呢？当浏览器访问服务器时，继承了Servlet的java就可以获取请求的信息，并返回结果。那服务器怎么调用这个java呢？答案是通过tomcat。浏览器发出URL请求到Tomcat，Tomcat通过Servlet这个容器，直接调用相应的java。java运行完后，再原路返回数据。

听起来有点像CGI哦。看看下面的CGI对比！

### Servlet程序 与 CGI 比较

与传统的 CGI 和许多其他类似 CGI 的技术相比，Java Servlet 具有更高的效率，更容易使用，功能更强大，具有更好的可移植性，更节省投资。在未来的技术发展过程中，Servlet 有可能彻底取代 CGI。

在传统的 CGI中，每个请求都要启动一个新的进程，如果 CGI 程序本身的执行时间较短，启动进程所需要的开销很可能反而超过实际执行时间。而在 Servlet 中，每个请求由一个轻量级的 Java 线程处理(而不是重量级的操作系统进程)。

在传统 CGI 中，如果有 N 个并发的对同一 CGI程序的请求，则该CGI程序的代码在内存中重复装载了 N 次;而对于 Servlet，处理请求的是 N 个线程，只需要一份 Servlet 类代码。在性能优化方面，Servlet 也比 CGI 有着更多的选择。

### jsp与servlet
jsp就是在html里面写java代码，servlet就是在java里面写html代码。

要想使用servlet必须把它放在特定位置而且必须对其映射配置； 
jsp可以放在和html同样位置（webapps根目录下或者webapps根目录下的子目录下）而且不需要配置，可以直接使用。

### Servlet没前途？
会了Servlet 没用，实际上，你还是应该从 Servlet 入门，再上 JSP，再上 JSP+BEAN。

强调的是:学了JSP，不会用 Java BEAN 并进行整合，等于没学。大家多花点力气在 JSP+BEAN 上。