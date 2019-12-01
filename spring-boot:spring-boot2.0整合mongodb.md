# 为什么使用mongodb

简单点概况就是：使用简单、性能优异。而且对spring5提出的响应式框架`webFlux`提供了完美支持(mysql暂且无法支持`webFlux`)。当然，也因为它的诸多便捷，总会有人对它的数据安全性等其他方面提出质疑，所以它的好坏就仁者见仁了，此篇文章注意介绍`MongoDB`和`spring boot`的整合方式。

# MongoDB相关准备

## 安装

我始终推荐docker的方式安装：

```dockerfile
docker run -d --network mongonetwork --name mongo -p 27017:27017 -e TZ="Asia/Shanghai" -e MONGO_INITDB_ROOT_USERNAME=账号 -e MONGO_INITDB_ROOT_PASSWORD=密码 mongo --wiredTigerCacheSizeGB 1.5
```

灵活使用`docker`不管是安装、删除、启动、管理都非常方便，下载客户端安装当然也是可以的，看个人习惯。

>特别注意，此时的账号密码不可以作为spring里面的账号密码，不然会提示连接拒绝。

## 数据准备
可以使用Navicat或者其他工具，使用创建时的账号密码访问MongoDB，然后执行如下命令：

创建`test`数据库

```sql
use test
```

创建数据库使用人员

```sql
db.createUser(
{
user:  "test",
pwd:  "test",
roles:  [ { role: "readWrite", db: "test" } ]
}
)
```

spring连接地址必须使用此账号密码

创建一条数据

```sql
db.blog.insert({
    "_id": ObjectId("5de23b1a8470240e9c2d8f52"),
    "title": "t1",
    "date": ISODate("2018-10-25T07:30:00.241Z"),
    "content": {
        "introduction": "哈哈",
        "detail": "嘻嘻"
    }
})
```

# Spring boot相关准备

## maven依赖

```xml
<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-mongodb</artifactId>
        </dependency>
```

## 配置文件

```properties
spring.data.mongodb.uri=mongodb://test:test@127.0.0.1:27017/test
```

## 相关实体类

### blog

由于MongoDB数据格式没有严格限制，字段对应的值还可以是一个`json`，这种时候需要字段类型可以是自己构造的实体类，实体类的字段对应第二层`json`的字段即可，如果第二层`json`里面还有`json`，以此类推。
```java
@Data
public class Blog {
    @Id
    private ObjectId id;
    private String title;
    private Date date;
    private Content content;
}

```

### centent

```java
@Data
public class Content {
    private String detail;
    private String introduction;
}
```
## repository

直接继承`MongoRepository`即可，`MongoRepository`中已经实现了大部分的增删改查功能，足够日常开发使用，具体有哪些，大家可以使用idea查看源码，这里就不多介绍了。

```java
public interface BlogRepository extends MongoRepository<Blog, ObjectId> {

}
```

到此，已经可以进行基本的MongoDB相关开发了。

## 功能测试

### service
BlogService:
```java
public interface BlogService {
    List<Blog> findAll();

}
```
BlogServiceImpl:
```java
@Service
public class BlogServiceImpl implements BlogService {

    private final BlogRepository blogRepository;

    public BlogServiceImpl(BlogRepository blogRepository) {
        this.blogRepository = blogRepository;
    }

    @Override
    public List<Blog> findAll() {
        return blogRepository.findAll();
    }
}
```

测试类:
```java
public class BlogServiceImplTest extends DemoApplicationTests {
    @Autowired
    private BlogService blogService;

    @Test
    public void findAll() {
        System.out.println(blogService.findAll());
    }
}
```

执行`findAll()`方法，控制台打印出：

```
[Blog(id=5de23b1a8470240e9c2d8f52, title=t1, date=Thu Oct 25 15:30:00 CST 2018, content=Content(detail=嘻嘻, introduction=哈哈))]
```

说明执行成功。