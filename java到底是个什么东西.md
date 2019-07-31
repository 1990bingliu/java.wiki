### java到底是个什么东西

java到底是啥啊，又是java se 、java ee 、java me ，我靠，还有jdk\jre\jvm还有jsp。
搞一大堆概念，视懂非懂的。

每个概念都知道是啥，他们的关系也能说得出，但是就是无法理解，到底本质的区别在哪里。

j2ee 是包含了j2se的，能理解啊，但是，包含体现在哪里？是因为j2ee能直接的引用的库类更多吗？

那如果我搭建的是j2se，突然想用j2ee中的一些库类，按理说是没有的这个库类，只要我下载导入一个相应的类，是不是就能使用？


### 理解jvm、jre、jdk
jvm是虚拟机，java可以跨平台运行的核心基础就是它。那有了*.class与jvm是否可以正常运行java了呢？不是的

jvm在解释运行*.class时，还引用了一些库，在JDK的安装目录里你可以找到jre目录，里面有两个文件夹bin和lib，其中bin就是那个虚拟机的实现，而lib就是，所说的库。

所以jre = jvm + 必须的库类，一个java只能在 jre中运行，而不仅仅只是安装了一个虚拟机

jdk又是什么呢？刚才说了 jre是java运行的必须条件，那如何开发这些程序呢？ 哪怕是用一个记事本写好的程序，也需要把它变成*.class吧，所以jdk提供了一些工具命令集，如`java`、`javac`等辅助开发java程序。

### j2ee,j2se,j2me
J2EE,J2SE,J2ME是java针对不同使用范畴提供不同的服务，也就是提供不同类型的类库。针对企业应用的J2EE（Java 2 Enterprise Edition）、针对普通PC应用的J2SE（Java 2 Standard Edition）和针对嵌入式设备及消费类电器的J2ME（Java 2 Micro Edition）三个版本。