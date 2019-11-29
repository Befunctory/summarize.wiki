#Mybatis
手写mybatis实现的步骤：
1. 加载连接mysql的配置文件，获取数据源datasource.
2. 扫包，扫描mappers包下面的所有接口文件(使用反射获取包下面的所有接口文件) 。
3. 创建SqlSession，定义SelectOne、SelectList等方法 
4. 调用mapper接口的某个方法(使用JDK动态代理，调用SqlSession对应的方法进行查询，并返回结果)

###  相关类的作用
1. DataSource:存放mysql的连接信息
2. XMLConfigurationBuilder:存放数据源和所有的mapper文件(类似@MapperScan注解的作用)
3. BaseExecutor:存放一级缓存使用的Map(成员变量)
4. MapperStatement:存放需要执行的SQL语句，以及SQLType(eg:select,update,delete,insert)，查询SQL的参数，SQL需要返回的什么对象。
5. PreparedStatement：SQL语句被预编译并存储在该对象中，然后可以使用此对象多次高效的执行该语句。
6. ResultSet：返回查询结果集

## mybatis动态代理的说明
使用的是JDK动态代理(面向接口开发的)

` public Object invoke(Object proxy, Method method, Object[] args)`

method为你具体执行的方法(eg:public abstract com.lx.extmybatis.entity.UserEntity 
                          com.lx.extmybatis.mappers.UserMapper.selectUser2(java.lang.String))

args代表执行该方法时传递的参数(eg:![1]([图片]))

然后再通过SqlSession调用查询方法(非SelectOne方法都走SelectList方法)返回查询结果



### Mybaties的一级缓存和二级缓存
1. 一级缓存
mybaties的一级缓存是SqlSession级别的缓存，在操作数据库的时候需要先创建SqlSession会话对象，在对象中有一个HashMap用于存储缓存数据，此HashMap是当前会话对象私有地，别的SqlSession会话对象无法访问。

具体流程：第一次执行select完毕会将查到的数据写入SqlSession内的HashMap中缓存起来，第二次执行select会从缓存中查数据，如果select相同且传的参数一样，那么就能从缓存中返回数据，不用去查询数据库，提高了效率。

注意事项：

如果SqlSession执行了DML操作(insert,update,delete),并commit了，那么mybatis就会清空当前SqlSession缓存中的所有数据，这样可以保证缓存中的数据永远和数据库的一致，避免出现脏读。

当一个SqlSession结束后那么它里面的一级缓存也就不存在了，mybatis默认是开启一级缓存的，不需要配置。

mybatis的缓存是基于[namespace:sql语句:参数]为KEY来进行缓存的。

服务器集群的时候，每个SqlSession有自己独立的缓存，相互之间不存在共享，所以在服务器集群的时候容易产生数据冲突问题。(eg:在AB两台服务器分别执行同一个SQL语句，此时缓存一致，如果这时，在A服务器执行DML语句，则A服务器缓存被清除，再次执行相同的SQL语句分别访问AB两台服务器，则此时B服务器的缓存数据还是历史数据，这时出现了数据不一致的情况)

### 如何禁止一级缓存
1. 开启二级缓存
2. 使用SqlSession强制清除缓存
3. 创建新的sqlSession连接

### 二级缓存
利用第三方存储，例如redis,echache等实现缓存。并且是可以支持分布式缓存共享。

### 如何实现二级缓存？
以下是伪代码

第一步自定义一个缓存类，实现ibatis的Cache接口
`public class MybatisRedisCache implements Cache ****`

第二步，需要集成二级缓存的Mapper加上这个注解
`@CacheNamespace(implementation = MybatisRedisCache.class)`
`public interface ChannelMapper***`

第三步，启动类开启二级缓存
`@EnableCaching`
`public class OrderApp {`


### 注意
mybatis中，只要发生了commit，就会clear Cache.

` public void commit() {`
        `if (this.clearOnCommit) {`
            `this.delegate.clear();`
        `}`

delegate=com.lx.mybatis_second_cache.cache.MybatisRedisCache

#### 一级缓存与二级缓存的区别
一级缓存的作用域在于同一个SqlSession级别，多个SqlSession缓存不会共享。而二级缓存是mapper级别的，只要访问的SQL以及参数相同，那么该缓存可被共享。

## MybatisMapper SQLSession源码分析
### SqlSession的作用
sqlSession提供select/insert/update/delete方法，每个线程都有它自己的SqlSession实例。SqlSession 的实例不是线程安全的，因此是不能被共享的。

### Executor执行器原理分析
1. SimpleExecutor:默认的Executor，每个SQL执行时都会创建新的statement
2. ResuseExecutoe:相同的SQL会复用statement
3. BatchExecutor:用于批处理的Executor
4. CachingExecutor:可缓存数据的Executor,用代理模式包装了其它类型的Executor


#### MybatisHandler作用
背景:
1. eg1->实体类有个data字段,存数据库的时候转换为毫秒数,读取的时候将毫秒数转换为date.
1. eg2->JavaBean对象List属性,在数据库存为字符串,读取的时候转换为List.


实现方法:继承BaseTypeHandler,重写父类方法.

`@MappedJdbcTypes({JdbcType.VARCHAR})`
`@MappedTypes({Date.class})`
`public class MyDateTypeHandler extends BaseTypeHandler<Date> {`
    `public void setNonNullParameter(PreparedStatement preparedStatement, int i, Date date, JdbcType jdbcType) throws SQLException {`
        `preparedStatement.setString(i, String.valueOf(date.getTime()));`
    `}`

    `public Date getNullableResult(ResultSet resultSet, String s) throws SQLException {`
        `return new Date(resultSet.getLong(s));`
    `}`

    `public Date getNullableResult(ResultSet resultSet, int i) throws SQLException {`
        `return new Date(resultSet.getLong(i));`
    `}`

    `public Date getNullableResult(CallableStatement callableStatement, int i) throws SQLException {`
        `return callableStatement.getDate(i);`
    `}`
`} `

PS:
1. @MapperedJdbcTypes:定义的是JdbcType类型,必须要是枚举类型.
1. @MapperedTypes:定义的是JavaType的数据类型,描述了哪些Java类型可被拦截
1. setNonNullParameter:重新定义写往数据库的数据.
1. 另外三个方法,将数据库读出的数据进行转换.
1. 在启用了自定义的TypeHandler之后,数据的读写都会被这个类所过滤.

返回结果配置:

`<resultMap id="resultMap" type="****.User">`
        `<result typeHandler="***.MyDateTypeHandler" column="regTime" javaType="java.util.Date"`
                `jdbcType="VARCHAR"`
                `property="regTime"/>`
`</resultMap> `

插入数据库配置:

`<insert id="insertUser">`
        `INSERT INTO user(regTime) VALUES (#{regTime,typeHandler=***.MyDateTypeHandler})`
`</insert> `









