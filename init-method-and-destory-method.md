Instead of using Spring's predefined interface methods, you can instead create and use your own methods. This way, you won't be tightly coupling your class to Spring. 

### Code below show custom init and destroy methods: 

`public class Square `
`{ `

   `String color ; `

    `public String getColor() `
    `{ `
         `return color; `
     `}`

      `public void setColor() `
     `{ `
          `this.color = color; `
     `} `


    `public void initIt() throws Exception {`
	  `System.out.println("Init method after properties are set : " + color);`
	`}`

	`public void cleanUp() throws Exception {`
	  `System.out.println("Do anything before Spring destroys the bean");`
	`}`
`}`


### Spring.xml configuration file: 

`<bean id="square" class="shape.Square"`
		`init-method="initIt" destroy-method="cleanUp">`

		`<property name="color" value="blue" />`
`</bean>`


### Init and cleanUp for all the beans: 

Instead of putting the init and cleanup in each and every bean definition, you can just put it in the beans tag. This way, Spring will look at each bean definition and execute the init and cleanup methods, if they are defined for that bean. 

### Code below shows the syntax: 

`<beans default-init-method = "myInit" default-destroy-method="cleanUp"> `
    `<bean id="square" class="shape.Square" autowire="byName"> `
    `<bean id="" ... `/>

`</beans>` 
