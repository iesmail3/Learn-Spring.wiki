When you instantiate the application context, it refers to Spring.xml, and creates all the beans inside the xml file. Notice that at this point, we have not invoked the getBean(). 

### Syntax of the instatioation: 

``ApplicationContext context = new  ClassPathXmlApplicationContext("spring.xml");``

Then, when I do the following: 

``Square  square = (Square) context.getBean("square");``

At this point, the ApplicationContext hands over the bean it has already initialized. Therefore, the bean ****IS NOT**** created when getBean is called. Rather, it is created when the App Context is instantiated. Having said that, it is possible to initialize the bean when the getBean() is called. To do that, you will have to manually configure the beans. But as long as you are not doing any configuration, the App Context will take care of the initialization. 








