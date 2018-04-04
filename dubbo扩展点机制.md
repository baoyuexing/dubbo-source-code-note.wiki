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
dubbo的容器，也是基于spring的方式，当然可以利用Tomcat或者jetty的方式，但是不建议，因为spring容器就完全可以满足dubbo服务暴露的功能，而不需要那些web容器的其他功能，避免资源浪费，!基于servlet的那一套规则!。
看一下Main.main()方法。
由main方法来引入dubbo的spi机制。
问题：dubbo是怎么找到spring的容器启动的呢？
dubbo.container里面的spring配置，

扩展接口
文件目录:dubbo/internal/扩展接口的类名
文件内容:key=接口类的实现类 【dubbo中扩展类】
## dubbo是如何获取SPI对象的？
