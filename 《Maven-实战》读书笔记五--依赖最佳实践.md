#### 排除依赖：
可能存在以下情况：

- 所依赖的第三方项目依赖了一个```SNAPSHOT```版本
- 所依赖的第三方项目引用了很多额外不需要的包
这个时候可以使用```exclusions```关键字排除多余的依赖
```
<groupId></groupId>
<artifactId></artifactId>
<version></version>
<exclusion>
<groupId></groupId>
<artifactId></artifactId>
</exclusion>
```

> 声明```exclusion```元素只需要```groupId```和```artifactId```两个元素即可，因为只需要这两个元素就能唯一定位依赖图中的依赖

> 在Maven解析后的依赖中，不可能存在```groupId```和```artifactId```相同的元素


#### 归类依赖

可以使用```properties```将相同的属性做一个统一的管理：
```
<properties>
<springframework.version> </springframework.version>
</properties>
```


#### 优化依赖

使用命令
```
mvn dependency:list
```
查看当前项目已解析的依赖
```
mvn dependency:tree 
```
查看依赖关系树
```
mvn dependency:analyze
```
查看依赖使用情况

> 使用```mvn dependency:analyze```查看依赖使用情况的时候，有些未被使用的依赖不能轻易删除。Maven只会分析编译主代码和编译测试代码的依赖，有些运行时代码和执行测试需要的代码依赖是发现不了的



