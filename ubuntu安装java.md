### 1.下载
https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html 

下载：jdk-8u221-linux-x64.tar.gz

> 注意 现在下载需要使用帐号登录（备忘：google邮箱帐号）

### 2.解压
```
sudo mkdir /usr/lib/jvm
sudo tar -zxvf jdk-8u221-linux-x64.tar.gz -C /usr/lib/jvm
```
将jdk-8u201-linux-i586.tar.gz 解压到/usr/lib/jvm目录

### 3. 环境配置
打开`~/.bashrc`文件，在第一行添加如下内容
```
export JAVA_HOME=/usr/lib/jvm/jdk1.8.0_221
export JRE_HOME=$JAVA_HOME/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:${JRE_HOME}/bin:$PATH
```

### 4. 测试
```
$ java -version
java version "1.8.0_221"
Java(TM) SE Runtime Environment (build 1.8.0_221-b11)
Java HotSpot(TM) 64-Bit Server VM (build 25.221-b11, mixed mode)
$ javac -version
javac 1.8.0_221
```