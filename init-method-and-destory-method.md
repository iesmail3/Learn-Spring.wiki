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

`<bean id="Square" class="shape.Square"`
		`init-method="initIt" destroy-method="cleanUp">`

		`<property name="color" value="blue" />`
`</bean>`



