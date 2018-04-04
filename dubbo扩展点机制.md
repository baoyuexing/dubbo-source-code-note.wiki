# spring的几个简单问题。
## spring是如何启动容器的？
## 获取spring中bean的方式怎么样？

# 上面的两点 我们是这么用的，dubbo也是这么用的。
4.dubbo的容器，也是基于spring的方式，当然可以利用Tomcat或者jetty的方式，但是不建议，因为spring容器就完全可以满足dubbo服务暴露的功能，而不需要那些web容器的其他功能，避免资源浪费，!基于servlet的那一套规则!。
演示一下dubbo的main方法，
5.由main方法来引入dubbo的spi机制。
问题・_・？dubbo是怎么找到spring的容器启动的呢？
6.dubbo.container里面的spring配置，
展示一下 几个配置文件。

扩展接口
文件目录:dubbo/internal/扩展接口的类名
文件内容:key=接口类的实现类 【dubbo中扩展类】