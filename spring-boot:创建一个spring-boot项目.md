# 为什么使用spring-boot

概念之类的我就不介绍了，简单说说我的使用感受吧。可以用两个字来概括它——简单。

- 配置简单：`java`开发一般都是网站开发，会使用`spring-mvc`，但是各种`spring.xml`、`web.xml`、`catlina.xml`等等`xml`配置简直是之前开发的噩梦。使用`boot`之后，一切配置都可以集中到`application.properties`这一个配置文件中，无论是配置的编写还是管理都方便很多。
- 部署简单：传统开发方式，需要打成`war`包，丢到对应版本的`tomcat`中，再启动`tomcat`。`boot`只需要运行`main`函数就可以了。既可以直接使用`maven`的`run`命令，也可以打成`jar`包使用`java`的`-jar`命令。
- 开发简单：可以无缝集成到`spring-cloud`架构的项目中去，具体使用感受用了就知道，还有一系列的`spring-boot-starter`的`maven`依赖，使开发变得便捷。
- 监控简单：只需要加入`spring-boot-actuator`你就可以对你的项目情况了如指掌。

# 如何创建spring-boot项目

## 快速创建

1. 打开IntelliJ IDEA（eclipse基本没用过了），`File->New->Project...`，选择`Spring Initializr`，`next`

![](https://qiniu.ouyanglol.com/blog/spring-boot:%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAspring-boot%E9%A1%B9%E7%9B%AE1.png-blog)
<center>图片(1)</center>

2. 按照提示随便填写相关内容，`next`

![描述](https://qiniu.ouyanglol.com/blog/spring-boot:%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAspring-boot%E9%A1%B9%E7%9B%AE2.png-blog)
<center>图片(2)</center>

3. 选择你可能需要的`jar`包，少选了也没关系，需要的时候去`pom.xml`里面添加便是，最开始选择一个`web`即可，`next`。

![在这里插入图片描述](https://qiniu.ouyanglol.com/blog/spring-boot:%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAspring-boot%E9%A1%B9%E7%9B%AE3.png-blog)
<center>图片(3)</center>

4. 输入你的项目名，`Finish`，项目就创建好了。

![在这里插入图片描述](https://qiniu.ouyanglol.com/blog/spring-boot:%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAspring-boot%E9%A1%B9%E7%9B%AE4.png-blog)
<center>图片(4)</center>

## 测试

1. 按照习惯，我会加入`spring-boot`的监控，maven里面加入
```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
```

2. 写一个测试接口

```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("test")
public class TestController {

    @GetMapping("hello")
    public String hello() {
        return "hello world";
    }
}
```

3. 启动项目

![在这里插入图片描述](https://qiniu.ouyanglol.com/blog/spring-boot:%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAspring-boot%E9%A1%B9%E7%9B%AE5.png-blog)
<center>图片(5)</center>

4. 访问测试地址

![在这里插入图片描述](https://qiniu.ouyanglol.com/blog/spring-boot:%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAspring-boot%E9%A1%B9%E7%9B%AE6.png-blog)
<center>图片(6)</center>

通过`actuator`插件可以看到，有一个刚才写好的接口的访问地址和请求方式，非常方便。

![在这里插入图片描述](https://qiniu.ouyanglol.com/blog/spring-boot:%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAspring-boot%E9%A1%B9%E7%9B%AE7.png-blog)
<center>图片(7)</center>

这样一个最基本的`spring-boot`项目就写好了，当然要用的实际项目开发上还需要集成很多插件和工具，之后会详细讲解。

# 项目地址
- **地址**: https://github.com/a252937166/spring-boot-demo.git
- **分支**: feature/base

>版权声明：本文为博主原创文章，转载请注明出处：https://blog.ouyanglol.com/article/details/254037