# java的注解（ @Annotation）

java注解是在JDK5时引入的新特性，鉴于目前大部分框架(如Spring)都使用了注解简化代码并提高编码的效率，因此掌握并深入理解注解对于一个Java工程师是来说是很有必要的事

实际上Java注解与普通修饰符(public、static、void等)的使用方式并没有多大区别，下面的例子是常见的注解：
```
public class AnnotationDemo extents BClass {
    //@Test注解修饰方法A
    @Test
    public static void A(){
        System.out.println("Test.....");
    }

    //一个方法上可以拥有多个不同的注解
    @Deprecated
    @SuppressWarnings("uncheck")
    public static void B(){

    }

    //重写方法
    @Override
    public String abcMethnd {
        return 'abcmethd';
    }
}
```


## 基本语法
```
//声明Test注解
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Test {

} 
```

@interface声明了Test注解，并使用@Target注解传入ElementType.METHOD参数来标明@Test只能用于方法上，

@Retention(RetentionPolicy.RUNTIME)则用来表示该注解生存期是运行时，从代码上看注解的定义很像接口的定义，确实如此，毕竟在编译后也会生成Test.class文件。

@Target和@Retention是由Java提供的元注解，所谓元注解就是标记其他注解的注解，下面分别介绍

### @Target
@Target 用来约束注解可以应用的地方（如方法、类或字段）,未指定时，可用于任意元素中，多个值用如下表示：

@Target(value={CONSTRUCTOR, FIELD, LOCAL_VARIABLE, METHOD, PACKAGE, PARAMETER, TYPE})

### @Retention
@Retention用来约束注解的生命周期，分别有三个值，源码级别（source），类文件级别（class）或者运行时级别（runtime），其含有如下：

* SOURCE：注解将被编译器丢弃（该类型的注解信息只会保留在源码里，源码经过编译后，注解信息会被丢弃，不会保留在编译好的class文件里）

* CLASS：注解在class文件中可用，但会被VM丢弃（该类型的注解信息会保留在源码里和class文件里，在执行的时候，不会加载到虚拟机中），请注意，当注解未定义Retention值时，默认值是CLASS，如Java内置注解，@Override、@Deprecated、@SuppressWarnning等

* RUNTIME：注解信息将在运行期(JVM)也保留，因此可以通过反射机制读取注解的信息（源码、class文件和执行的时候都有注解的信息），如SpringMvc中的@Controller、@Autowired、@RequestMapping等。


## 注解元素及其数据类型
前文中@Test内部没有定义其它元素，称为标记注解（marker annotation），而一般自定义的注解中，会包含元素，方便处理器使用。如下：
```
/**
 * Created by wuzejian on 2017/5/18.
 * 对应数据表注解
 */
@Target(ElementType.TYPE)//只能应用于类上
@Retention(RetentionPolicy.RUNTIME)//保存到运行时
public @interface DBTable {
    String name() default "";
}
```

@DBTable使用如下：
```
//在类上使用该注解
@DBTable(name = "MEMBER")
public class Member{
   //...
}
```

### 注解定义的元素数据类型
关于注解支持的元素数据类型除了上述的String，还支持如下数据类型

* 所有基本类型（int,float,boolean,byte,double,char,long,short）
* String
* Class
* enum
* Annotation （注解也可作为元素类型，即嵌套注解）
* 上述类型的数组 

### 快捷方式
若注解中定义了`value`元素，且value是唯一需要赋值的元素，使用时不需要用key=value的方法，直接在括号内给出值即可
```
//定义注解
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
@interface IntegerVaule{
    int value() default 0;
    String name() default "";
}

//使用注解
public class QuicklyWay {

    //当只想给value赋值时,可以使用以下快捷方式
    @IntegerVaule(20)
    public int age;

    //当name也需要赋值时必须采用key=value的方式赋值
    @IntegerVaule(value = 10000,name = "MONEY")
    public int money;

}
```

## java内置注解及其它元注解

### @Override:用于标明此方法覆盖了父类的方法，源码如下：
```
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.SOURCE)
public @interface Override {
}
```

### @Deprecated: 用于标明已经过时的方法或类，源码如下，关于@Documented稍后分析
```
@Documented
@Retention(RetentionPolicy.RUNTIME)
@Target(value={CONSTRUCTOR, FIELD, LOCAL_VARIABLE, METHOD, PACKAGE, PARAMETER, TYPE})
public @interface Deprecated {
}
```

### @SuppressWarnnings:用于有选择的关闭编译器对类、方法、成员变量、变量初始化的警告，其实现源码如下
```
@Target({TYPE, FIELD, METHOD, PARAMETER, CONSTRUCTOR, LOCAL_VARIABLE})
@Retention(RetentionPolicy.SOURCE)
public @interface SuppressWarnings {
    String[] value();
}

### 其内部有一个String数组，主要接收值如下 ###
# deprecation：使用了不赞成使用的类或方法时的警告；
# unchecked：执行了未检查的转换时的警告，例如当使用集合时没有用泛型 (Generics) 来指定集合保存的类型; 
# fallthrough：当 Switch 程序块直接通往下一种情况而没有 Break 时的警告;
# path：在类路径、源文件路径等中有不存在的路径时的警告; 
# serial：当在可序列化的类上缺少 serialVersionUID 定义时的警告; 
# finally：任何 finally 子句不能正常完成时的警告; 
# all：关于以上所有情况的警告。
```

### @Documented 被修饰的注解会生成到javadoc中
使用@Documented元注解定义的注解(@DocumentA)将会生成到javadoc中