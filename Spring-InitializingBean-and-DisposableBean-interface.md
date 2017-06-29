### 1. InitializingBean interface. 

It is called when you want to execute some code after the beans have been set and before the main method code is executed. 
Real life application: Creating database connections or validating third party services at the time of initialization before any client request. 

Code below shows how to implement the interface and override the method: 

`public class Square implements InitializingBean { `

  `@Override `
  `public void afterPropertiesSet() throws Exception(){ `

     `System.out.println("Code to be executed right after bean initialization"); `

`  }`

`} `

### 2. DisposableBean interface.

Spring will call the destroy method of this interface before actually destroying the bean. 

Code below sows how to implement the interface and override the method: 

`public class Square implements DisposableBean { `

`@Override `
`public void destroy() throws Exception(){ `

     `System.out.println("Code to be executed right before the bean is destroyed"); `
`}`

`} `

The use of these two interfaces is not recommended InitializingBean and DisposableBean interface, because they are tightly coupling the code to Spring. A better approach should be to specify the init-method and destroy-method attributes in your bean configuration file.
