**Bean definition inheritance** is a concept of creating a template bean in your Spring.xml, where other beans can then either override the attributes of the template been or add onto it. 

For example: Let's say I have a Shape class which contains a list of points and a draw method to draw the points . 

## Shape.java 

` public class Shape{`

	
	`private List<Point> points;`

	`public List<Point> getPoints() {`
		`return points;`
	`}`

	`public void setPoints(List<Point> points) {`
		`this.points = points;`
	`}`
	
	
	`public void draw(){ `
		
		
	   `for(Point point: points){ `
		   
		   `System.out.println( "Shape points : " +  point.getX() + " " +  point.getY());`
	   `}`
	`}`
`}`

This shape class will be use to provide points and draw the point coordinates for any shape.Suppose I have a rectangle class which inherits the shape class. Suppose that every shape has atleast one point. So, the Point List in the shape class will have pointA by default, as seen in Spring.xml file. 

## Shape bean definition in Spring.xml 

> ` <bean id="shape" class="com.example.demo.Shape" abstract="true">`
> 	        `<property name = "points"> `
> 	        	`<list> `
> 	        	     `<ref bean = "pointA" /> `
> 	        	`</list>`
> 	        `</property> `
>    `</bean>`


## Rectangle bean definition in Spring.xml 

The rectangle bean will inherit the shape bean definition and add another point to the inherited Point list. To do that, we need to use attribute **merge = "true"** in the rectangle bean. 

`<bean id="rectangle" class="com.example.demo.Rectangle" parent = "shape">`
         `<property name = "points" > `
	         `<list merge = "true">`
	         	`<ref bean = "pointB"></ref>`
	         `</list>`
         `</property>	 `
`</bean>`


### Let's test the code: 

**Main method: **

`Rectangle  rectangle = (Rectangle) context.getBean("rectangle"); `
`rectangle draw(); `

### Output: 

> Shape points : 0 0

> Shape points : 10 10