# JPA+QueryDsl使用

## 引言

不可否认的是 JPA 使用是非常方便的，极简化的配置，只需要使用注解，无需任何 xml 的配置文件，语义简单易懂，但是，以上的一切都建立在单表查询的前提下的，我们可以使用 JPA 默认提供的方法，简单加轻松的完成 CRUD 操作。

但是如果涉及到多表动态查询， JPA 的功能就显得有些捉襟见肘了，虽然我们可以使用注解 `@Query` ，在这个注解中写 SQL 或者 HQL 都是在拼接字符串，并且拼接后的字符串可读性非常的差，当然 JPA 还为我们提供了 `Specification` 来做这件事情，从我个人使用体验上来讲，可读性虽然还不错，但是在初学者上手的时候， `Predicate` 和 `CriteriaBuilder` 使用方式估计能劝退不少人，而且如果直接执行 SQL 连表查询，获得是一个 `Object[]` ，类型是什么？字段名是什么？这些都无法直观的获得，还需我们手动将 `Object[]` 映射到我们需要的 `Model` 类里面去，这种使用体验无疑是极其糟糕的。

这一切都在 QueryDSL 出世以后终结了， QueryDSL 语法与 SQL 非常相似，代码可读性非常强，异常简介优美，，并且与 JPA 高度集成，无需多余的配置，从笔者个人使用体验上来讲是非常棒的。可以这么说，只要会写 SQL ，基本上只需要看一下示例代码完全可以达到入门的级别。

## QueryDSL 简介

QueryDSL 是一个非常活跃的开源项目，目前在 Github 上的发布的 Release 版本已经多达 251 个版本，目前最新版是 5.0.0，并且由 Querydsl Google组 和 StackOverflow 两个团队提供支持。

QueryDSL 是一个框架，可用于构造静态类型的类似SQL的查询。可以通过诸如 QueryDSL 之类的 API 构造查询，而不是将查询编写为内联字符串或将其外部化为XML文件。

例如，与简单字符串相比，使用 API 的好处是

- IDE中的代码完成
- 几乎没有语法无效的查询
- 可以安全地引用域类型和属性
- 更好地重构域类型的更改

## QueryDSL 使用实战

示例工程依赖组件

| 组件名称                     | 版本   | 说明                            |      |
| ---------------------------- | ------ | ------------------------------- | ---- |
| Spring Boot                  | 2.4.6  |                                 |      |
| spring-boot-starter-data-jpa | 2.4.6  | 根据Spring boot版本依赖关系得到 |      |
| querydsl                     | 4.4.0  | 根据Spring boot版本依赖关系得到 |      |
| mysql-connector-java         | 8.0.25 |                                 |      |
|                              |        |                                 |      |



###  引入 Maven 依赖

代码清单：pom.xml

------

```xml
<!--QueryDSL支持-->
<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-apt</artifactId>
    <scope>provided</scope>
</dependency>
<!--QueryDSL支持-->
<dependency>
    <groupId>com.querydsl</groupId>
    <artifactId>querydsl-jpa</artifactId>
</dependency>
```

- 这里无需指定版本号，已在 `spring-boot-dependencies` 工程中定义。

### 添加 Maven 插件

添加这个插件是为了让程序自动生成 query type (查询实体，命名方式为："Q"+对应实体名)。 上文引入的依赖中 querydsl-apt 即是为此插件服务的。

注：在使用过程中,如果遇到 query type 无法自动生成的情况，用maven更新一下项目即可解决(右键项目 -> Maven -> Update Folders)。

代码清单：pom.xml

------

```xml
<plugins>
    <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin>
    <plugin>
        <groupId>com.mysema.maven</groupId>
        <artifactId>apt-maven-plugin</artifactId>
        <version>1.1.3</version>
        <executions>
            <execution>
                <goals>
                    <goal>process</goal>
                </goals>
                <configuration>
                    <outputDirectory>target/generated-sources</outputDirectory>
                    <processor>com.querydsl.apt.jpa.JPAAnnotationProcessor</processor>
                </configuration>
            </execution>
        </executions>
    </plugin>
</plugins>
```

**执行maven命令**
然后在IDEA中选中你的MavenProject按钮，选中你的maven项目，双击compile按钮：

![image-20221123140924901](E:\csc\work-daily\jpa+querydsl.assets\image-20221123140924901.png)

执行完成后，会在`{项目路径}/target/generated-sources`下生成相应的实体的QeryDsl查询对象。

![image-20221123141101271](E:\csc\work-daily\jpa+querydsl.assets\image-20221123141101271.png)

设置该Q对象为项目源码，在工程中引入使用，选择生成对应路径，右键-》mark directory as-》mark as Sources root

![image-20221123141323239](E:\csc\work-daily\jpa+querydsl.assets\image-20221123141323239.png)

## 框架集成引用

`BaseRepository`中继承`QuerydslPredicateExecutor`

```java
@NoRepositoryBean
public interface BaseRepository<T extends BaseEntity> extends JpaRepository<T, Long>, JpaSpecificationExecutor<T>,QuerydslPredicateExecutor<T> {

}
```

`BaseService`中引入`JPAQueryFactory`构建查询使用

```java
@MetaData("基础服务实现")
public abstract class BaseService<T extends BaseEntity> {

    public abstract BaseRepository<T> getRepository();
    @PersistenceContext
    protected EntityManager entityManager;
    
    protected JPAQueryFactory jpaQueryFactory;
    
    @PostConstruct
    public void init(){
        jpaQueryFactory = new JPAQueryFactory(entityManager);
    }
}
```

## QueryDsl使用样例

### 基础使用

#### 更新和删除

在 JPA 中已经为我们提供了非常简便的更新和删除的使用方式，我们完全没有必要使用 QueryDSL 的更新和删除，不过这里还是给出用法，供大家参考：

```java
@Override
public Long update(String id, String nickName) {
    QUserModel userModel = QUserModel.userModel;
    // 更新
    return jpaQueryFactory.update(userModel).set(userModel.nickName, nickName).where(userModel.id.eq(id)).execute();
}

@Override
public Long delete(String id) {
    QUserModel userModel = QUserModel.userModel;
    // 删除
    return jpaQueryFactory.delete(userModel).where(userModel.id.eq(id)).execute();
}
```

#### 简单查询

QueryDSL 在查询这方面可以说玩的非常花了，比如一些有关 `select()` 和 `fetch()` 常用的写法如下：

```java
@Override
public List<String> selectAllNameList() {
    QUserModel userModel = QUserModel.userModel;
    // 查询字段
    return jpaQueryFactory.select(userModel.nickName).from(userModel).fetch();
}

@Override
public List<UserModel> selectAllUserModelList() {
    QUserModel userModel = QUserModel.userModel;
    // 查询实体
    return jpaQueryFactory.selectFrom(userModel).fetch();
}

@Override
public List<UserDTO> selectAllUserDTOList() {
    QUserModel userModel = QUserModel.userModel;
    QLessonModel lessonModel = QLessonModel.lessonModel;
    // 连表查询实体并将结果封装至DTO
    return jpaQueryFactory
            .select(
                    Projections.bean(UserDTO.class, userModel.nickName, userModel.age, lessonModel.startDate, lessonModel.address, lessonModel.name)
            )
            .from(userModel)
            .leftJoin(lessonModel)
            .on(userModel.id.eq(lessonModel.userId))
            .fetch();
}

@Override
public List<String> selectDistinctNameList() {
    QUserModel userModel = QUserModel.userModel;
    // 去重查询
    return jpaQueryFactory.selectDistinct(userModel.nickName).from(userModel).fetch();
}

@Override
public UserModel selectFirstUser() {
    QUserModel userModel = QUserModel.userModel;
    // 查询首个实体
    return jpaQueryFactory.selectFrom(userModel).fetchFirst();
}

@Override
public UserModel selectUser(String id) {
    QUserModel userModel = QUserModel.userModel;
    // 查询单个实体，如果结果有多个，会抛`NonUniqueResultException`。
    return jpaQueryFactory.selectFrom(userModel).fetchOne();
}
```

#### 复杂查询操作

上面列举了简单的查询，但实际我们会遇到相当复杂的操作，比如子查询，多条件查询，多表连查，使用示例如下：

```java
@Service
public class LessonServiceImpl implements LessonService {

    @Autowired
    JPAQueryFactory queryFactory;

    @Override
    public List<LessonModel> findLessonList(String name, Date startDate, String address, String userId) throws ParseException {
        QLessonModel lessonModel = QLessonModel.lessonModel;
        SimpleDateFormat simpleDateFormat = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss");
        // 多条件查询示例
        return jpaQueryFactory.selectFrom(lessonModel)
                .where(
                        lessonModel.name.like("%" + name + "%")
                        .and(lessonModel.address.contains(address))
                        .and(lessonModel.userId.eq(userId))
                        .and(lessonModel.startDate.between(simpleDateFormat.parse("2018-12-31 00:00:00"), new Date()))
                )
                .fetch();
    }

    @Override
    public List<LessonModel> findLessonDynaList(String name, Date startDate, String address, String userId) throws ParseException {
        QLessonModel lessonModel = QLessonModel.lessonModel;
        SimpleDateFormat simpleDateFormat = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss");

        // 动态查询示例
        BooleanBuilder builder = new BooleanBuilder();

        if (!StringUtils.isEmpty(name)){
            builder.and(lessonModel.name.like("%" + name + "%"));
        }

        if (startDate != null) {
            builder.and(lessonModel.startDate.between(simpleDateFormat.parse("2018-12-31 00:00:00"), new Date()));
        }

        if (!StringUtils.isEmpty(address)) {
            builder.and(lessonModel.address.contains(address));
        }

        if (!StringUtils.isEmpty(userId)) {
            builder.and(lessonModel.userId.eq(userId));
        }

        return jpaQueryFactory.selectFrom(lessonModel).where(builder).fetch();
    }

    @Override
    public List<LessonModel> findLessonSubqueryList(String name, String address) {
        QLessonModel lessonModel = QLessonModel.lessonModel;
        // 子查询示例，并无实际意义
        return jpaQueryFactory.selectFrom(lessonModel)
                .where(lessonModel.name.in(
                        JPAExpressions
                                .select(lessonModel.name)
                                .from(lessonModel)
                                .where(lessonModel.address.eq(address))
                ))
                .fetch();
    }
}
```



### 动态条件列表查询

原来使用Specification方式查询列表如下：

```java
public List<ProjectInfo> findListByDepartmentCode(String departmentCode, Boolean finish, String keyword) {
        return  getRepository().findAll((Specification<ProjectInfo>) (root, criteriaQuery, criteriaBuilder) -> {
            List<Predicate> predicateList = new ArrayList<>();
            if (StringUtils.isNotBlank(keyword)) {
                predicateList.add(criteriaBuilder.like(root.get("projectName"), "%" + keyword.replaceAll("\\s+", "") + "%"));
            }
            if (finish != null) {
                predicateList.add(criteriaBuilder.equal(root.get("finish"),finish));
            }
            if (StringUtils.isNotBlank(departmentCode)) {
                predicateList.add(criteriaBuilder.equal(root.get("departmentCode"),departmentCode));
            }
            predicateList.add(criteriaBuilder.equal(root.get("disabled"), false));
            Predicate[] pre = new Predicate[predicateList.size()];
            pre = predicateList.toArray(pre);
            criteriaQuery.orderBy(criteriaBuilder.desc(root.get("sort")), criteriaBuilder.desc(root.get("id")));
            return criteriaQuery.where(pre).getRestriction();
        });
    
    }
```

转换为QueryDsl查询为：

```java
public List<ProjectInfo> findListByDepartmentCodeDsl(String departmentCode, Boolean finish, String keyword) {
    QProjectInfo qProjectInfo = QProjectInfo.projectInfo;
    // 动态查询
    BooleanBuilder builder = new BooleanBuilder();
    if (StringUtils.isNotBlank(keyword)) {
        builder.and(qProjectInfo.projectName.like("%" + keyword.replaceAll("\\s+", "") + "%")) ;
    }
    if (finish != null) {
        builder.and(qProjectInfo.finish.eq(finish));
    }
    if (StringUtils.isNotBlank(departmentCode)) {
        builder.and(qProjectInfo.departmentCode.eq(departmentCode));
    }
    builder.and(qProjectInfo.disabled.eq(false));
    return jpaQueryFactory.selectFrom(qProjectInfo)
            .where(builder)
            .orderBy(qProjectInfo.sort.desc(),qProjectInfo.id.desc())
            .fetch();
}
```

### 动态条件分页查询

原使用Specification的分页查询样例为：

```java
public PageModel<ProjectInfo> findPageByDepartmentCode(Integer pageNumber, Integer pageSize, String departmentCode, Boolean finish, String keyword) {
    Pageable pageable;
    pageNumber = pageNumber >= 1 ? (pageNumber - 1) : 0;
    pageable = PageRequest.of(pageNumber, pageSize);
    Page<ProjectInfo> page = getRepository().findAll((Specification<ProjectInfo>) (root, criteriaQuery, criteriaBuilder) -> {
        List<Predicate> predicateList = new ArrayList<>();
        if (StringUtils.isNotBlank(keyword)) {
            predicateList.add(criteriaBuilder.like(root.get("projectName"), "%" + keyword.replaceAll("\\s+", "%") + "%"));
        }
        if (finish != null) {
            predicateList.add(criteriaBuilder.equal(root.get("finish"),finish));
        }
        if (StringUtils.isNotBlank(departmentCode)) {
            predicateList.add(criteriaBuilder.equal(root.get("departmentCode"),departmentCode));
        }
        predicateList.add(criteriaBuilder.equal(root.get("disabled"), false));
        Predicate[] pre = new Predicate[predicateList.size()];
        pre = predicateList.toArray(pre);
        criteriaQuery.orderBy(criteriaBuilder.asc(root.get("finish")), criteriaBuilder.desc(root.get("sort")),criteriaBuilder.desc(root.get("id")));
        return criteriaQuery.where(pre).getRestriction();
    }, pageable);
    return PageModel.of(page);

}
```

转换为QueryDsl方式如下：

```java
public PageModel<ProjectInfo> findPageByDepartmentCodeDsl(Integer pageNumber, Integer pageSize, String departmentCode, Boolean finish, String keyword) {
    Pageable pageable;
    pageNumber = pageNumber >= 1 ? (pageNumber - 1) : 0;
    QProjectInfo qProjectInfo =QProjectInfo.projectInfo;
    Sort sort = Sort.by(Sort.Direction.ASC, "finish").and(Sort.by(Sort.Direction.DESC,"sort")).and(Sort.by(
            Sort.Direction.DESC,"id"));
    pageable = PageRequest.of(pageNumber, pageSize,sort);
    // 动态查询示例
    BooleanBuilder builder = new BooleanBuilder();

    if (StringUtils.isNotBlank(keyword)) {
       builder.and(qProjectInfo.projectName.like("%" + keyword.replaceAll("\\s+", "") + "%")) ;
    }
    if (finish != null) {
        builder.and(qProjectInfo.finish.eq(finish));
    }
    if (StringUtils.isNotBlank(departmentCode)) {
        builder.and(qProjectInfo.departmentCode.eq(departmentCode));
    }
    builder.and(qProjectInfo.disabled.eq(false));
    //使用jpa的分页查询方法
    Page<ProjectInfo> page = projectInfoRepository.findAll(builder,pageable);
    return PageModel.of(page);
}
```

### 动态条件连表查询

```java
private List<ThematicPolygonal> findListByConditionAndUser(String district, String town, Long categoryId,
            Long thematicId, String taskType, CheckTaskStatus checkTaskStatus, String address, User user) {
        
        QThematicPolygonal qThematicPolygonal = QThematicPolygonal.thematicPolygonal;
        // 动态查询示例
        BooleanBuilder builder = new BooleanBuilder();
        if (StringUtils.isNotBlank(district)) {
            builder.and(qThematicPolygonal.district.eq(district));
        }
        if (StringUtils.isNotBlank(town)) {
            builder.and(qThematicPolygonal.town.eq(town));
        }
        if (categoryId != null) {
            builder.and(qThematicPolygonal.thematicInfo.thematicCategory.id.eq(categoryId));
        }
        
        if (thematicId != null) {
            builder.and(qThematicPolygonal.thematicInfo.id.eq(thematicId));
        }
        if (StringUtils.isNotBlank(taskType)) {
            builder.and(qThematicPolygonal.taskType.eq(taskType));
        }
        
        if (checkTaskStatus != null) {
            builder.and(qThematicPolygonal.checkTaskStatus.eq(checkTaskStatus));
        }
        if (StringUtils.isNotBlank(address)) {
            builder.and(qThematicPolygonal.address.like("%" + address.replaceAll("\\s+", "") + "%"));
        }
   		
        QCheckTaskAssignInfo qCheckTaskAssignInfo = QCheckTaskAssignInfo.checkTaskAssignInfo;
    	//连表查询
        JPAQuery<ThematicPolygonal> wSelect = jpaQueryFactory.select(qThematicPolygonal).from(qThematicPolygonal)
                .innerJoin(qCheckTaskAssignInfo).on(qThematicPolygonal.polygonalNo.eq(qThematicPolygonal.polygonalNo),
                        qCheckTaskAssignInfo.checkerId.eq(user.getId()))
                
                .where(builder);
        return wSelect.fetch();
    }
```

### 动态条件分页连表查询

```java
private PageModel<ThematicPolygonal> findPageByConditionAndUser(Integer pageNumber, Integer pageSize,
            String district, String town, Long categoryId, Long thematicId, String taskType,
            CheckTaskStatus checkTaskStatus, String address, User user) {
        Pageable pageable;
        pageNumber = pageNumber >= 1 ? (pageNumber - 1) : 0;
        QThematicPolygonal qThematicPolygonal = QThematicPolygonal.thematicPolygonal;
        Sort sort = Sort.by(Sort.Direction.DESC, "sort").and(Sort.by(Sort.Direction.DESC, "id"));
        pageable = PageRequest.of(pageNumber, pageSize, sort);
        // 动态查询示例
        BooleanBuilder builder = new BooleanBuilder();
        if (StringUtils.isNotBlank(district)) {
            builder.and(qThematicPolygonal.district.eq(district));
        }
        if (StringUtils.isNotBlank(town)) {
            builder.and(qThematicPolygonal.town.eq(town));
        }
        if (categoryId != null) {
            builder.and(qThematicPolygonal.thematicInfo.thematicCategory.id.eq(categoryId));
        }
        
        if (thematicId != null) {
            builder.and(qThematicPolygonal.thematicInfo.id.eq(thematicId));
        }
        if (StringUtils.isNotBlank(taskType)) {
            builder.and(qThematicPolygonal.taskType.eq(taskType));
        }
        
        if (checkTaskStatus != null) {
            builder.and(qThematicPolygonal.checkTaskStatus.eq(checkTaskStatus));
        }
        if (StringUtils.isNotBlank(address)) {
            builder.and(qThematicPolygonal.address.like("%" + address.replaceAll("\\s+", "") + "%"));
        }
        QCheckTaskAssignInfo qCheckTaskAssignInfo = QCheckTaskAssignInfo.checkTaskAssignInfo;
        JPAQuery<ThematicPolygonal> wSelect = jpaQueryFactory.select(qThematicPolygonal).from(qThematicPolygonal)
                .innerJoin(qCheckTaskAssignInfo).on(qThematicPolygonal.polygonalNo.eq(qThematicPolygonal.polygonalNo),
                        qCheckTaskAssignInfo.checkerId.eq(user.getId())).where(builder);
        
        QueryResults<ThematicPolygonal> queryResults = wSelect.offset(pageable.getOffset())
                .limit(pageable.getPageSize()).fetchResults();
        List<ThematicPolygonal> thematicPolygonals = queryResults.getResults();
        long total = queryResults.getTotal();
        //使用jpa的分页查询方法
        Page<ThematicPolygonal> page = new PageImpl<>(thematicPolygonals, pageable, total);
        return PageModel.of(page);
    }
```



### Mysql 聚合函数

QueryDSL 已经内置了一些常用的 Mysql 的聚合函数，如果遇到 QueryDSL 没有提供的聚合函数也无需慌张， QueryDSL 为我们提供了 `Expressions` 这个类，我们可以使用这个类手动拼接一个就好，如下示例：

```java
@Override
public String mysqlFuncDemo(String id, String nickName, int age) {

    QUserModel userModel = QUserModel.userModel;

    // Mysql 聚合函数示例

    // 聚合函数-avg()
    Double averageAge = jpaQueryFactory.select(userModel.age.avg()).from(userModel).fetchOne();

    // 聚合函数-sum()
    Integer sumAge = jpaQueryFactory.select(userModel.age.sum()).from(userModel).fetchOne();

    // 聚合函数-concat()
    String concat = jpaQueryFactory.select(userModel.nickName.concat(nickName)).from(userModel).fetchOne();

    // 聚合函数-contains()
    Boolean contains = jpaQueryFactory.select(userModel.nickName.contains(nickName)).from(userModel).where(userModel.id.eq(id)).fetchOne();

    //Expressions方式使用聚合函数-DATE_FORMAT()
    String date = jpaQueryFactory.select(Expressions.stringTemplate("DATE_FORMAT({0},'%Y-%m-%d')", userModel.createDate)).from(userModel).fetchOne();

    return null;
}
```

## 示例代码

[示例代码-Gitee](https://github.com/meteor1993/spring-boot-examples/tree/master/spring-boot-jpa-querydsl)

[springboot-querydsl-example](https://github.com/KevinBlandy/springboot-querydsl-example)

## 参考

[《QueryDSL 官方文档》](http://querydsl.com/static/querydsl/latest/reference/html/)

[Spring Boot （六）： 为 JPA 插上翅膀的 QueryDSL](https://juejin.cn/post/6844903955240058887)

[SpringData Jpa(4)SpringDataJPA 整合QueryDSL](https://blog.csdn.net/qq_43681755/article/details/107511827)