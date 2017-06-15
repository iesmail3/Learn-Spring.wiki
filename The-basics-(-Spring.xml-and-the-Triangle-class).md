### Spring.xml

`<bean id="pointA"  class="com.example.demo.Point">`
	`<property name="x" value="0"> </property>`

	`<property name="y" value="0"> </property>`

`</bean>`
`<bean id="pointB"  class="com.example.demo.Point">`
	`<property name="x" value="10"> </property>`
	`<property name="y" value="10"> </property>`
`</bean>`
`<bean id="pointC"  class="com.example.demo.Point">`
	`<property name="x" value="20"> </property>`
	`<property name="y" value="20"> </property>`
`</bean>`

`<bean id="pointD"  class="com.example.demo.Point">`
	`<property name="x" value="20"> </property>`
	`<property name="y" value="20"> </property>`
`</bean>`


 

Suppose you have a class called Square which has 4 point objects. The following code shows how to create a Sqaure bean without autoriwing. 

## Square Bean Without Autowiring: 

` <bean id="square" class="com.example.demo.Square">`
	`<property name="pointA"   ref="pointA" ></property>`
	`<property name="pointB"   ref="pointB" ></property>`
	`<property name="pointC"   ref="pointC" ></property>`
	`<property name="pointC"   ref="pointD" ></property> `
`</bean>`


### AutoWiring: 

Autowiring helps to remove some of the configuration by intelligently guessing what the reference is. 

 

## Autowiring By Name: 

If the names of the dependent variables in a class are same as the bean names, Spring will initialize those variables by linking them with the bean names. 


## Square bean with Autowiring byName: 

`<bean id="square" class="com.example.demo.Square" autowire="byName"> </bean>`
