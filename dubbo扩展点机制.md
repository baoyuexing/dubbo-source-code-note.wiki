# spring的几个简单问题。
## spring是如何启动容器的？
常见的一种在本地使用main方法启动spring的方法
```java
    public static void main(String[] args) throws Exception {
        ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext(new String[]{"META-INF/spring/dubbo-demo-provider.xml"});
        context.start();
        ...
        //System.in.read(); // 按任意键退出
        context.close();
    }
```
## spring是如何获取Bean对象的？
```java
HelloWorld obj = (HelloWorld) context.getBean("helloWorld");
```
# dubbo的几个简单问题
## dubbo是如何启动容器的？
这个大家应该都知道，通过com.alibaba.dubbo.container.Main.main方法来启动的。里面大概有几个步骤
1. 从dubbo.properties里面读取dubbo.container这个配置；
2. 使用Container接口的ExtensionLoader中获取具体的Container实现类；
3. 执行Container接口的start方法；
4. 用一个死循环，hold保留主线程；
5. 当主线程被外部终止时，会触发 shutdownhook，执行Container的stop与close方法，并通知主线程正常走完代码，并最终停止。

dubbo的容器，也是基于spring的方式，当然可以利用Tomcat或者jetty的方式，但是不建议，因为spring容器就完全可以满足dubbo服务暴露的功能，而不需要那些web容器的其他功能，避免资源浪费，!基于servlet的那一套规则!。
看一下Main.main()方法。
由main方法来引入dubbo的spi机制。
问题：dubbo是怎么找到spring的容器启动的呢？
dubbo.container里面的spring配置，

扩展接口
文件目录:dubbo/internal/扩展接口的类名
文件内容:key=接口类的实现类 【dubbo中扩展类】
## dubbo是如何获取SPI对象的？
