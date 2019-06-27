## 注入Spring表达式值
作用：从指定的properties文件中加载value信息  
1、引入util命名空间：
```
xmlns:util="http://www.springframework.org/schema/util"
xsi:schemaLocation="http://www.springframework.org/schema/util
    http://www.springframework.org/schema/util/spring-util.xsd"
```
2、配置文件位置
`<util:properties id="dbPara" location="resouece/db.properties"/>`
3、配置bean
```
<bean id="dataSource" class="com.service.MyDataSource">
    <property name="username" value="#{dbPara.username}"></property>
    <property name="password" value="#{dbPara.password}"></property>
    <property name="url" value="#{dbPara.url}"></property>
</bean>
```