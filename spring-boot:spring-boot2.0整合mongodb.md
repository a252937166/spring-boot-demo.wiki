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