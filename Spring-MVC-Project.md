### MVC in a Nut Shell 

Spring MVC is an architecture that is responsible for developing **flexible** and **loosely coupled** web application. After receiving an HTTP request, DispatcherServlet consults the HandlerMapping (configuration files) to call the appropriate Controller. The Controller takes the request and calls the appropriate service methods and set model data and then returns view name to the DispatcherServlet. The DispatcherServlet will take help from ViewResolver to pickup the defined view for the request. Once view is finalized, The DispatcherServlet passes the model data to the view which is finally rendered on the browser. 

### The project 

This project is a simple web app which performs CRUD operation on the user data. Technologies used: Spring MVC, JSON, Hibernate, MySQL. 

### Web.XML (Deployment Descriptor) 

Web.xml must reside in WEB-INF folder. Tomcat reads this file in order to deploy the web app. 

`<web-app id="WebApp_ID" version="2.4" `
	`xmlns="http://java.sun.com/xml/ns/j2ee" `
	`xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" `
	`xsi:schemaLocation="http://java.sun.com/xml/ns/j2ee `
	`http://java.sun.com/xml/ns/j2ee/web-app_2_4.xsd">`
	
  `<display-name>Archetype Created Web Application</display-name>`

`<!--   you want to store data which is common for whole application and if it doesn't change frequently you can use <context-param> -->`
	`<context-param>`
	  	`<param-name>ApplicationContext</param-name>`
	  	`<param-value>/WEB-INF/applicationContext.xml</param-value>`
	 `</context-param>`
	 
`<!--  this is the servlet that handles that maps the web request to the appropritate controller method -->`
  	`<servlet>`
        `<servlet-name>SpringMVC</servlet-name>`
        `<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>`
        `<load-on-startup>1</load-on-startup>`
    `</servlet>`

    `<servlet-mapping>`
        `<servlet-name>SpringMVC</servlet-name>`
        `<url-pattern>/</url-pattern>`
    `</servlet-mapping>`
    
    `<listener>`
    `<listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>`
	`</listener>`
`</web-app>`


### Explanation of Web.xml (Deployment Descriptor) 

In the web.xml file, you tell Spring what do to when a request comes in by specifiying the servlet name and the servlet mapping. The servlet name is "SpringMVC" and it maps to the DispatcherClass, which is provided by Spring. 
The dispatcher class is the front controller, the very first controller which decides which controller will handle the request via URI mapping. In the servlet mapping tag, I mapped the SpringMVC to "/". This means that if a user were to type in anything after "SpringMVC/", then the dispatcher will take care of that request by finding the appropriate controller. 

The second important thing is the ContextLoadListener. This class  is specifically in charge of bootstrapping (and orderly shutdown) the Spring ApplicationContext.

The third important thing is the ApplicationContext. Under this tag, we specify an xml file which handles the code that is does not change frequently and that is to be used by the entire application. This includes, but not limited to, DB connection setting, session, etc. Next, will look at **ApplicationContext** file. 


### ApplicationContext

The first thing we do here is specify autowiring. This basically allows use to use annotations and skip manual process of creating the beans in configuration file (Spring.xml).  

`<!-- Enable autowire -->`
 	`<context:component-scan base-package="com" />`

In short, component-scan is a helpful tag which allows a user to skip writing the code that manually creates the beans as well as the reference to any other beans. Annotations are a nice feature but by themselves they do nothing whatsoever. They just annotate stuff. You need a processing tool to find the annotations and do something with them. For more detailed info: refer [here. ](https://stackoverflow.com/a/7456501/3938789)

The second tag in the Application context is the following: 

`<mvc:annotation-driven />` 

<mvc:annotation-driven /> declares explicit support for annotation-driven MVC controllers (i.e. @RequestMapping, @Controller, although support for those is the default behaviour), as well as adding support for declarative validation via @Valid and message body marshalling with @RequestBody/ResponseBody.


Next, we have : 


This includes static resources like JavaScript or CSS or images in a JSP page.

`<mvc:resources mapping="/resources/**" location="/resources/" />`

It scans for a CSS, JS, or an image inside the resources folder at the same level as WEB-INF. Put static resources like cs, js or images into this folder webapp\resources.


Next, we have the DB configuration: 

 ` <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource">`
		`<property name="driverClassName" value="com.mysql.jdbc.Driver" />`
		`<property name="url" value="jdbc:mysql://localhost:3306/demo" />`
		`<property name="username" value="imran" />`
		`<property name="password" value="myPassword" />`
	`</bean>`

This code allows database pooling and defined "demo" as the database name together with the userName and Password. 


Next, we have sessionFactory definition: 

`<!-- Session Factory Declaration -->`
	`<bean id="sessionFactory"`
		`class="org.springframework.orm.hibernate4.LocalSessionFactoryBean">`
		`<property name="dataSource" ref="dataSource" />`
		`<property name="packagesToScan" value="com.entities" />`
		`<property name="hibernateProperties">`
			`<props>`
				`<prop key="hibernate.dialect">org.hibernate.dialect.MySQLDialect</prop>`
				`<prop key="hibernate.show_sql">true</prop>`
				`<prop key="hibernate.enable_lazy_load_no_trans">true</prop>`
				`<prop key="hibernate.default_schema">demo</prop>`
				`<prop key="format_sql">true</prop>`
				`<prop key="use_sql_comments">true</prop>`
				`<!-- <prop key="hibernate.hbm2ddl.auto">create</prop> -->`
			`</props>`
		`</property>`
	`</bean>`

A session needs to know the database connection ( which we have already defined) 
It then needs to know where the POJO's are located. 
We then configure the hibernate properties: 
1. Specify the dialect that Hibernate should use to construct SQL queries. 
2. Show the SQL on the console. 
. Lazy Loading simply means loading data you need currently instead of loading whole bunch of data at once which you won't use now. Thereby making application load time faster than usual.Lazy fetching decides whether to load child objects while loading the Parent Object. Lazy = true (means not to load child). By default the lazy loading of the child objects is true.
4. Specify the schema 
5. Format the generated SQL statement to make it more readable, but takes up more screen space. :)
6. Hibernate will put comments inside all generated SQL statements to hint what’s the generated SQL trying to do. 

Next, we specify the transaction manager ( Who will take care of the CRUD operations). 

	`<tx:annotation-driven transaction-manager="transactionManager" />`
	
	 `<bean id="transactionManager"`
        `class="org.springframework.orm.hibernate4.HibernateTransactionManager">`
        `<property name="sessionFactory" ref="sessionFactory" />`
    `</bean>`
    
The tx annotation for transaction manager allows you to use the @Transactional annotation, which basically saves you from writing more code to when dealing with transactions. More info [here ](https://stackoverflow.com/a/21625428/3938789)

There is also a transactionManager bean. This bean is the Spring Hibernate transaction manager that will handle transaction related boilerplate code and wiring for us. We needed to define the session factory that the transaction manager will use to create sessions. 


### Structure of the MVC project 

This MVC project is structured as seen below: 

1. The Controller class called UserController.java. 
2. UserDAO Interface and UserDAOImpl -> This is the Data access layer. The interface provides the necessary methods to communicate with the DB and the class impplements the interface and overrides the methods. 
3. UserService interface and UserServiceImpl. This is the service layer. It is in this layer that the business logic resides. Since this is a simple application, the UserServiceImpl does not contain the code for business logic. It simply calls the DAO methods. 

### User.java (Entity class) 

`@Entity`
`@Table(name="USER")`
`public class User {`

  `@Id`
  `@GeneratedValue(strategy = GenerationType.AUTO)`
  `@Column(name="ID", nullable = false)`
  `private int id;`
  
  `@Column(name="USERNAME", nullable = false)`
  `private String username;`
  
  `@Column(name="NAME", nullable = false)`
  `private String name;`
  
  `public int getId() {`
    `return id;`
  `}`
  
  `public void setId(int id) {`
    `this.id = id;`
  `}`

  `public String getUsername() {`
    `return username;`
  `}`
  
  `public void setUsername(String username) {`
    `this.username = username;`
  `}`
  
  `public String getName() {`
    `return name;`
  `}`
  
  `public void setName(String name) {`
    `this.name = name;`
  `}`
  
`}`


**nullable = false **  **: Why is it important ?**

If you create the column as NOT NULL but don't tell JPA it's not null, JPA will assume that null values are OK. When you try to save an object with nulls, it'll proceed to send that to the DB and you'll get a DB level error. This increases log spam in the database and it's much harder to determine from the error which column(s) of which table(s) were the problem, let alone map them back to their JPA names.

### userDAO.java

`public interface UserDAO {`

  `void insertUser(User user);`
  
  `User getUserById(int userId);`
  
  `User getUser(String username);`
  
  `List<User> getUsers();`
`}`


### UserDAOImpl

`@Repository`

`@Transactional`

`public class UserDAOImpl implements UsersDao{`

	`@Autowired`
	`SessionFactory session;`
	
	`public boolean saveOrUpdate(User user) {`
		`// TODO Auto-generated method stub`
		`session.getCurrentSession().saveOrUpdate(user);`
		`return true;`
	`}`

	`public List<Users> list() {`
		`return session.getCurrentSession().createQuery("from User").list();`
	`}`

	`public boolean delete(User user) {`
		`try{`
			`session.getCurrentSession().delete(user);`
		`}catch(Exception ex){`
			`return false;`
		`}`
		
		`return true;`
	`}`
	
	
`}`


**@Repository** – annotate classes at persistence layer, which will act as database repository.

**@Autowired** - SessionsFactory is already configured in the Application Context. So, we just autowire it here. 

**SessionFactory** - Hibernate SessionFactory is the factory class through which we get sessions and perform database operations.

**Hibernate saveOrUpdate**  - results into insert or update queries based on the provided data. If the data is present in the database, update query is executed. Hibernate looks at the @Id variable that you’ve defined in the User class! If there’s an actual ID value assigned to your object, then that means it must already exist in the database and therefore this operation should be an UPDATE… if there’s no ID valued populated in the Userobject (i.e. it’s null), then it should be a new row and it performs an INSERT.

**CreateQuery** - Allows you to write a shorthand version of your SQL ( i.e, without select * )  in the case of fetching whole table. 

### UserService Interface

`public interface UserService {`
	`public boolean saveOrUpdate(User user);`
	`public List<User> list();`
	`public boolean delete(User user);`
`}`


### UserServiceImpl 

`@Service`
`public class UsersServiceImpl implements UserService{`

	`@Autowired`
	`UserDao userDao;`
	
	`public boolean saveOrUpdate(User user) {`
		`return userDao.saveOrUpdate(user);`
	`}`

	`public List<User> list() {`
		`// TODO Auto-generated method stub`
		`return userDao.list();`
	`}`

	`public boolean delete(User user) {`
		`// TODO Auto-generated method stub`
		`return userDao.delete(user);`
	`}	`
	
`}`

**@Service** - @Service annotation is used in your service layer and annotates classes that perform service tasks, often you don't use it but in many case you use this annotation to represent a best practice. For example, you could directly call a DAO class to persist an object to your database but this is horrible. It is pretty good to call a service class that calls a DAO. This is a good thing to perform the separation of concerns pattern.

### user.jsp 

This class is the VIEW or Presentation layer.

`<%@ page language="java" contentType="text/html; charset=ISO-8859-1"`
    `pageEncoding="ISO-8859-1"%>`
`<!DOCTYPE html>`
`<html>`

`<head>`
`<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">`
`<link rel="stylesheet" href="main.css">`
`<title>Users</title>`
`<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>`
`</head>`
`<body onload="load();">`

		`<input type="hidden" id="user_id">`
		`Name: <input type="text" id="name" required="required" name="user_name"><br>`
		`Email: <input type="email" id="email" required="required" name="email"><br>`
		`<button onclick="submit();">Submit</button>`
	
	

		`<table id="table" border=1>`
			`<tr> <th> Name </th> <th> Email </th> <th> Edit </th> <th> Delete </th> </tr>`
		
		`</table>`
			
	
	`<script type="text/javascript">`
	`data = "";`
	`submit = function(){`
		 
			`$.ajax({`
				`url:'saveOrUpdate',`
				`type:'POST',`
				`data:{user_id:$("#user_id").val(),user_name:$('#name').val(),email:$('#email').val()},`
				`success: function(response){`
						`alert(response.message);`
						`load();		`
				`}				`
			`});			`
	`}`
	
	`delete_ = function(id){		 `
		 `$.ajax({`
			`url:'delete',`
			`type:'POST',`
			`data:{user_id:id},`
			`success: function(response){`
					`alert(response.message);`
					`load();`
			`}				`
		`});`
`}`
	

	`edit = function (index){`
		`$("#user_id").val(data[index].user_id);`
		`$("#name").val(data[index].user_name);`
		`$("#email").val(data[index].email);`
		
	`}`
	
	
	`load = function(){	`
		`$.ajax({`
			`url:'list',`
			`type:'POST',`
			`success: function(response){`
					`data = response.data;`
					`$('.tr').remove();`
					`for(i=0; i<response.data.length; i++){					`
						`$("#table").append("<tr class='tr'> <td> "+response.data[i].user_name+" </td> <td> "+response.data[i].email+" </td> <td> <a href='#' onclick= edit("+i+");> Edit </a>  </td> </td> <td> <a href='#' onclick='delete_("+response.data[i].user_id+");'> Delete </a>  </td> </tr>");`
					`}			`
			`}				`
		`});`
		
	`}`
		
	`</script>`
	
`</body>`
`</html>`


When the dispatcher servlet receives this URL : **http://localhost:8080/SpringMVC/user/page** , it invokes the Controller. The controller maps the URL and renders the users.jsp page. When this page is rendered, there is a method that is called when this page loads ( **onload = load()**). This method populates the table with the data. 

So, how does it load the data? 

The load method contains a parameter called URL which has the value of list. It also has a parameter called type with value POST. These two values are mapped in the Controller class. If a match is found, then that method in Controller class is executed: 

`@RequestMapping(value="/list", method=RequestMethod.POST)`
	`public @ResponseBody Map<String,Object> getAll(Users users){`
		`Map<String,Object> map = new HashMap<String,Object>();`
	
			`List<Users> list = userServices.list();`
			
			`if (list != null){`
				`map.put("status","200");`
				`map.put("message","Data found");`
				`map.put("data", list);`
			`}else{`
				`map.put("status","404");`
				`map.put("message","Data not found");`
				
			`}`
		
		`return map;`
	`}`

This methods creates a map and adds the data together with other information such as status message and a success or error number. Notice that there is one key in the map called "data". This key is used by the load method in the ajax response to fetch the User data. 

Just like the load method, the submit and delete method also work the same way. 

A slightly tricky part is the edit method. When you click on the edit link in the UI, the edit method is invoked and all it does is set the value of the row you selected in the text boxes. Then after you edit the values and hit the submit button. The saveOrUpdate method is called. This method, as we mentioned earlier, takes care of both save and update requests. 

### UserController.java 


`@Controller`
`@RequestMapping("user")`
`public class UsersController {`
	
	`@Autowired`
	`UsersService userServices;`
	
	`@RequestMapping(value="/page", method = RequestMethod.GET)`
	`public ModelAndView getPage(){`
		`ModelAndView view =new ModelAndView("user");`
		`return view;`
	`}`
	
	`@RequestMapping(value="/saveOrUpdate", method=RequestMethod.POST)`
	`public @ResponseBody Map<String,Object> getSaved(Users user){`
		`Map<String,Object> map = new HashMap<String,Object>();`
		
		`if(userServices.saveOrUpdate(user)){`
			`map.put("status","200");`
			`map.put("message","Your record have been saved successfully");`
		`}`
		
		`return map;`
	`}`
	
	
	`@RequestMapping(value="/list", method=RequestMethod.POST)`
	`public @ResponseBody Map<String,Object> getAll(User user){`
		`Map<String,Object> map = new HashMap<String,Object>();`
	
			`List<Users> list = userServices.list();`
			
			`if (list != null){`
				`map.put("status","200");`
				`map.put("message","Data found");`
				`map.put("data", list);`
			`}else{`
				`map.put("status","404");`
				`map.put("message","Data not found");`
				
			`}`
		
		`return map;`
	`}`
	
	
	`@RequestMapping(value="/delete", method=RequestMethod.POST)`
	`public @ResponseBody Map<String,Object> delete(User user){`
		`Map<String,Object> map = new HashMap<String,Object>();`
		
		`if(userServices.delete(user)){`
			`map.put("status","200");`
			`map.put("message","Your record have been deleted successfully");`
		`}`
		
		`return map;`
	`}`
`}`


Click [here](https://stackoverflow.com/a/5055390/3938789) for an explanation of ModelView class.


### SpringMVC-servlet.xml 

` <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">`
      `<property name="prefix" value="/WEB-INF/views/" />`
      `<property name="suffix" value=".jsp" />`
   `</bean>`

This xml file contains the above bean definition. What this does is defines the path for the views as well as the suffix of the view. As a result, you dont have to write the whole path and the suffix in the controller: 

`ModelAndView view =new ModelAndView("user");`

Instead of 

`ModelAndView view =new ModelAndView("/WEB-INF/views/user.jsp");`
