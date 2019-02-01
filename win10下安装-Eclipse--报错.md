### 问题
安装完成 Java SE Development Kit 8u201后，配置好了环境变量，可以正常运行java程序，但是安装官方的Eclipse IDE [下载](https://www.eclipse.org/downloads/)，总是会报错

### 相关现象
* 下载eclipse-inst-win64.exe 运行后，报错：failed to load the jni shared library
* java 的默认安装目录下（C:\Program Files\Java\jdk-11.0.1），并没有jre目录，但是配置时环境变量时，却配置了jre相关的目录
* 网上很多说java 64与 eclipse 32不匹配，然而不是
### 解决办法
* 下载JRE[官方JRE](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)，安装后，再次安装Eclipse后，正常运行