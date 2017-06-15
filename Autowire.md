## AutoWiring: 

Autowiring helps to remove some of the configuration by intelligently guessing what the reference is. 

 

### Autowiring By Name: 

If the names of the dependent variables in a class are same as the bean names, Spring will initialize those variables by linking them with the bean names. 


### Square bean with Autowiring byName: 

`<bean id="square" class="com.example.demo.Square" autowire="byName"> </bean>`
