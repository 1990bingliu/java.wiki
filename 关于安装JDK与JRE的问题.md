### 为什么安装完JDK还有安装JRE？

之所以需要两套 jre ，是因为可以分担工作；当用户只需要执行 java 的程序时，那么 c:\program files\java\jre 下的 jre 就 ok ！当用户是 java 程序员，需要 java 开发环境，那么开发时，系统就会优先去找“ java 、 javac ”这些命令本身的目录或者他们的父目录的 jre ；这样开发时一般运行的是 jdk 下的 jre ；而运行外部程序时，一般运行的是c:\program files\java\jre ，实现了分工，不同的 jre 负责各自范围的内容；

### 为什么安装jre不需要配置也可正常运行`java`命令?
我们一在cmd中输入java不就JDK目录下的java.exe。但是我们在配置系统变量时，并没有配置jre，而只配置了jdk。为什么可以正常运行java.exe呢？
这是因为，在安装jre时，已经把java.exe安装到`Windows/system32`目录下了，所以可以正常使用`java命令`

但时，如果开发人员需要编译java原程序，则是需要安装jdk的，也需要配置jdk的环境变量后，才可以使用`javac`命令