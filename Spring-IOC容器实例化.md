## Spring IOC容器实例化的两种方式

1、ApplicationContext ac = new ClassPathXmlApplicationContext("applicationContext.xml");  
2、ApplicationContext ac1 = new FileSystemXmlApplicationContext("web/WEB-INF/applicationContext.xml");

建议使用第一种方式，没有前缀默认去项目的classpath下相对路径查找，若报以下错误，需要配置下classpath，IDEA的配置方法如下(自动下载spring需要的jar包也是此处)：  
```diff  
- nested exception is java.io.FileNotFoundException:   
- class path resource [applicationContext.xml] cannot be opened because it does not exist  
```  
![](https://github.com/GuanJingDan/blogs/blob/GuanJingDan-wiki-1/1.jpg)  
一：ClassPathXmlApplicationContext 
1.没有前缀：默认为项目的classpath下相对路径 
ApplicationContext appCt = new ClassPathXmlApplicationContext("app.spring.xml"); 

2.前缀classpath：表示的是项目的classpath下相对路径 
ApplicationContext appCt = new ClassPathXmlApplicationContext("classpath:app.spring.xml"); 

3.使用前缀file 表示的是文件的绝对路径 
ApplicationContext appCt = new ClassPathXmlApplicationContext("file:D:/app.spring.xml"); 

4.可以同时加载多个文件 
String[] xmlCfg = new String[] { "classpath:base.spring.xml","app.spring.xml"}; 
ApplicationContext appCt = new ClassPathXmlApplicationContext(xmlCfg); 

5.使用通配符加载所有符合要求的文件 
ApplicationContext appCt = new ClassPathXmlApplicationContext("*.spring.xml"); 

二：FileSystemXmlApplicationContext 
1.默认为项目工作路径 即项目的根目录 
ApplicationContext appCt2 = new FileSystemXmlApplicationContext("src/main/resources/app.spring.xml"); 

2.前缀classpath：表示的是项目的classpath下相对路径 
ApplicationContext appCt2 = new FileSystemXmlApplicationContext("classpath:app.spring.xml"); 

3.使用前缀file 表示的是文件的绝对路径 
ApplicationContext appCt2 = new FileSystemXmlApplicationContext("file:D:/app.spring.xml"); 
ApplicationContext appCt2 = new FileSystemXmlApplicationContext("D:/app.spring.xml"); 

4.可以同时加载多个文件 
String[] xmlCfg = new String[] { "src/main/resources/base.spring.xml","classpath:app.spring.xml"}; 
ApplicationContext appCt2 = new FileSystemXmlApplicationContext(xmlCfg); 

5.使用通配符加载所有符合要求的文件 
ApplicationContext appCt2 = new FileSystemXmlApplicationContext("classpath:*.spring.xml"); 
