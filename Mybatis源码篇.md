#Mybatis
手写mybatis实现的步骤：
1. 加载连接mysql的配置文件，初始化数据源datasource.
2. 扫包，扫描mappers包下面的所有接口文件(使用反射获取包下面的所有接口文件)
3. 把获取到的所有mapper文件放入configuration里面，通过key-value的方式存放起来。
4. 创建SqlSession
5. 通过SqlSession获取mapper接口(使用JDK动态代理)
6. 执行mapper接口的某个方法(使用JDK动态代理)