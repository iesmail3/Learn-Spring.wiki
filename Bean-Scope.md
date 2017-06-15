# Singleton Scope 

By default, all beans have a singleton scope. This means that the ApplicationContext initializes the beans only once per Spring container, no matter how many times they are called by the getBean. For instance, if you have a Square bean in Spring.xml and you created two objects in your main class like this: 

`Square  square1 = (Square) context.getBean("square");`

`Square  square2 = (Square) context.getBean("square");`

Both square1 and square2 will refer to the same bean. 


### Example: 

`Square  square1 = (Square) context.getBean("square"); `
		
`Point pointA = new Point(-10,-10); `

`square1.setPointA(pointA);`

`Square square2 = (Square) context.getBean("square"); `

`square1.draw();`
`System.out.println("Drawing Square 2 \n");`
`square2.draw();`


### Result: 

> Point A = (-10 -10)
> Drawing Square 2 

> Point A = (-10 -10)


# Prototype Scope

New bean created per every bean request or a reference in the bean request. For example, if a square bean is referencing a point bean, then each time you request a Square bean, you will indirectly get a new instance of not just the Square bean, but also the Point bean.

Intuitively, if you are using prototype scope, then a bean will be created when you call the getBean method, unlike in Singleton where the beans will be created when AppContext is initialized. This makes sense because with prototype scope, you want a new instance of bean everytime you call the getBean method. 


### Example: 

`<bean id="square" class="com.example.demo.Square" autowire="byName" scope="prototype"> </bean>`

`Square  square1 = (Square) context.getBean("square"); `
		
`Point pointA = new Point(-10,-10); `

`square1.setPointA(pointA);`

`Square square2 = (Square) context.getBean("square"); `

`square1.draw();`
`System.out.println("Drawing Square 2 \n");`
`square2.draw();`

### Result: 

> Point A = (-10 -10)
> Drawing Square 2 

> Point A = (0 0)


Notice that square2's points are **(0,0)** , and not **(-10, -10)**. 





# Web-Aware Context Bean Scope 

This scope ties well with JSP servlets. 

### Request Scope
Creates a new bean per servlet request

### Session Scope 
Creates a new bean per session 

### Global Session 
New bean per HTTP Global Session 
 
