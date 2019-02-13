# 方法一（快捷傻瓜式安装）
## 添加ppa
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
```
## 安装oracle-java-installer
```
sudo apt-get install oracle-java8-installer
```

## 设置系统默认jdk
```
sudo update-java-alternatives -s java-8-oracle
```
## java安装测试
```
java -version
javac -version
```

# 方法二
```
分为下面5个步骤
   1.官网下载JDK
   2.解压缩,放到指定目录
   3.配置环境变量
   4.设置系统默认JDK
　 5. 测试jdk
```

## 下载文件
官网中选择相应的 .gz包下载 [官网链接](http://www.oracle.com/technetwork/articles/javase/index-jsp-138363.html) 

## 解压缩,放到指定文件夹
```
sudo mkdir /usr/lib/jvm
sudo tar -zxvf jdk-7u60-linux-x64.gz -C /usr/lib/jvm
```

## 修改环境变量
```
sudo vim ~/.bashrc
```
追加以下内容
```
#set oracle jdk environment
export JAVA_HOME=/usr/lib/jvm/jdk1.7.0_60  ## 这里要注意目录要换成自己解压的jdk 目录
export JRE_HOME=${JAVA_HOME}/jre  
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib  
export PATH=${JAVA_HOME}/bin:$PATH  
```

## 设置默认版本

```
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.7.0_60/bin/java 300  
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk1.7.0_60/bin/javac 300  
sudo update-alternatives --install /usr/bin/jar jar /usr/lib/jvm/jdk1.7.0_60/bin/jar 300   
sudo update-alternatives --install /usr/bin/javah javah /usr/lib/jvm/jdk1.7.0_60/bin/javah 300   
sudo update-alternatives --install /usr/bin/javap javap /usr/lib/jvm/jdk1.7.0_60/bin/javap 300   
```

执行`$ sudo update-alternatives --config java`
```
若是初次安装jdk,会有下面的提示
There is only one alternative in link group java (providing /usr/bin/java): 
/usr/lib/jvm/jdk1.7.0_60/bin/java
否者,选择合适的jdk
```

## 测试
```
java -version
javac -version
```

