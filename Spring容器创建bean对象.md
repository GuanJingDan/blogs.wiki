## Spring容器创建bean对象的三种方法：
### 一、用构造器来实例化  
1、Spring配置文件applicationContext.xml中配置一条bean
```
<bean id="userdao" class="com.test.UserDao" scope="singleton" init-method="init" destroy-method="destroy" lazy-init="true"></bean>
```
2、实例化Spring的IOC容器对象,·
```
ApplicationContext ac=new ClassPathXmlApplicationContext("applicationContext.xml");
UserDao ud = (UserDao)ac.getBean("userdao");
```
scope属性默认单例，scope="singleton"时在容器ac创建时实例化，scope="prototype"时在ac.getBean()时实例化。  
若不想让singleton bean在容器初始化时被实例化，可使用lazy-init="true"属性延迟到第一次被用时（getbean("userdao")）实例化。  
在顶级<beans/>中的default-lazy-init="true"属性可为容器中所有bean指定延迟实例化特性
销毁方法只适合单例。
init-method属性：实例化bean对象时自动触发init-method指定的方法。
### 二、用静态工厂方法
1、在DaoFactory类中创建一个静态方法，返回UserDao实例
```
public class DaoFactory {
    public static UserDao createUserDao(){
        return new UserDao();
    }
}
```
2、配置一条bean，factory-method属性值为第一步创建的静态方法   
```
<bean id="userdao1" class="com.test.DaoFactory" factory-method="createUserDao"></bean>
```
3、UserDao ud1 = (UserDao)ac.getBean("userdao1");
### 三、用实例工厂方法
1、若实例工厂中，方法不是静态的：
```
public class DaoFactory {
    public UserDao getInstance(){
        return new UserDao();
    }
    public UserDao
}
```
2、bean做如下定义
```
<!-- 定义实例工厂Bean -->
<bean id="daoFactory" class="com.test.DaoFactory" />
<!-- 使用实例工厂Bean创建Bean -->
<bean id="userdao2" factory-bean="daoFactory" factory-method="getInstance" ></bean>
```
3、UserDao ud1 = (UserDao)ac.getBean("userdao2");