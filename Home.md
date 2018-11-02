简介
-

这是一个用来储存自己在写java的过程中, 搞出来的一些工具类. 

目录
-

<!-- TOC -->

- [密码](#密码)
- [框架文件生成](#框架文件生成)
- [排序](#排序)
- [Entity转化](#entity转化)
- [Aspect](#aspect)
- [依赖](#依赖)
     - [maven](#maven)
     - [gradle](#gradle)

<!-- /TOC -->
#### 密码

在网上找的一个密码加密的java实现, 采用的pbkdf2算法, 写的挺全面<br>
简单的翻译了一下他的注释, 就保存在repo里面了

#### 框架文件生成

在汉得的时候他们有一些在初始化一个服务的时候必须要的一些文件<br>
手动写的太麻烦, 就写了一个工具类, 来自动生成文件<br>
是通过sql的创建table语句来生成各种文件

```java
//前面是sql文件路径, 后面的生成文件的保存路径(必须是一个文件夹)
GenerateFrameworkFileBySQL.generate("C:\\sql.sql", "C:\\");
```


#### 排序

感觉这个类没什么必要, 但还是添加了进去<br>
List<T>, 这个类可以根据T里面的一个字段名来对这个list进行排序

#### Entity转化

这个类是在汉得"实习"的时候写的一个类<br>
汉得那边DO, E, DTO, 相互转化, 需要自己去实现一个转化的接口, 我觉得麻烦, 所以就写了一个用反射来转化的工具类<br>

```java
List<T> list = new ArrayList<>();
//指定要排序的字段名; desc, asc
SortUtil.doSort(new Sort(String fieldName, Direction direction), list);
```

#### Aspect

将如下代码添加在启动类里面, 并在需要的方法上面加上
<a href=https://github.com/LuomingXuOrg/JavaUtil/blob/master/src/main/java/com/github/luomingxuorg/javaUtil/Annotation/EnableAspectScope.java>@EnableAspectScope</a>

```java
@Bean
public AspectLog aspectLog()
{
    return new AspectLog();
}
```

#### 依赖

###### maven
```xml
<dependency>
    <groupId>com.github.luomingxuorg</groupId>
    <artifactId>JavaUtil</artifactId>
    <version>$version</version>
</dependency>
```
###### gradle
```groovy
compile 'com.github.luomingxuorg:JavaUtil:$version'
```