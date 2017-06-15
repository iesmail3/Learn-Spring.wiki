## AutoWiring: 

Autowiring helps to remove some of the configuration by intelligently guessing what the reference is. 

 

### Autowiring By Name: 

If the names of the dependent variables in a class are same as the bean names, Spring will initialize those variables by linking them with the bean names. 


### Square bean with Autowiring byName: 

`<bean id="square" class="com.example.demo.Square" autowire="byName"> </bean>`


### Autowire By Type: 

Autowire by type works by autowiring a member variable's type with the bean'c class. 

So, suppose the Square class had only one Point object ( Point pointA), and the bean had only one bean definition of class Point. In that case, autowire by type will work since there is one to one mapping between the variable type and the bean class. Notice that autowire by type **WILL NOT** work in the scenario where we have more than point object in our Square class even if there are  same number of bean definitions of the point class in the Spring.xml. So don't try to be clever!!
