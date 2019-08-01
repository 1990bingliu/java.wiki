## 通过eclipse创建第一个java程序

### step.1 创建一个新的java项目

`File` -> `New` -> `Java Project` : 输入项目名 `myJavaProject` -> `Finish`
```
项目的命名规则
```

### step.2 创建一个新的Package
`File` -> `New` -> `Package` : 输入包名 `bing.com` -> `Finish`
```
Package 的命名规则 通常参考域名结构 xxx.yyy.xxx
```

### step.3 创建一个新的Class
左侧资源管理器中 选择“bing.com”这个Package，`File` -> `New` -> `Class` 或直接右键New->Class

输入类名 `HelloWorld` -> `Finish`

### step.4 编码`HelloWorld`
```
package bing.com;

public class HelloWorld {
	public static void main(String []args) {
		System.out.println("Hello world");
	}
}
```

### step.5 运行HellowWorld

选择HelloWorld.java ,`右键` -> `run as` -> `java application`

```
run as:   正常运行
debug as: 调试模式下运行，可以设置调试断点等
```
