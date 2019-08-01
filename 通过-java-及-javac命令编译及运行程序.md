### 通过java及javac命令创建

1. 创建文件`HelloWorld.java`
```
mkdir -p myJavaProject/{src,bin} # 创建项目及结构
cd myJavaProject/src             # 进入源代码目录
mkdir -p src/bing/com            # 创建包
touch bing/com/HelloWorld.java   # 创建HelloWorld类
gedit bing/com/HelloWorld.java   # 编辑代码
```

"HelloWorld.java"代码如下
```
package bing.com
public class HelloWorld {
    /* 第一个Java程序
     * 它将打印字符串 Hello World
     */
    public static void main(String []args) {
        System.out.println("Hello World"); // 打印 Hello World
    }
}
```
2. 使用javac编译
```
cd myJavaProject/                    # 进入项目根目录
javac -d bin/ src/bing/com/*.java    # 批量编译包下的java文件
```


3. 使用java运行程序
```
cd myJavaProject/
java -classpath bin/ bing.com.HelloWorld
```

注意：
```
-classpath 当需要使用的类还在当前目录时，则需要该参数指定类的目录
bing.com.HelloWorld 必须与HelloWorld.java中声明的 package 保持一样，否则运行时会出现找不类的错误

Error: Could not find or load main class HelloWorld
```


