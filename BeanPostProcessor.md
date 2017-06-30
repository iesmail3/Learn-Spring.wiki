BeanPostProcessor is an interface which provides two methods, namely: postProcessBeforeInitialization, postProcessAfterInitialization.

The methods are self-explanatory. One is called before initializing the bean and the other is called after initializing. The difference between this interface and the InitializingBean interface or the custom init and cleanUp method is that the latter are defined inside the bean. In other words, they are bean specific. BeanPostProcessor is called before and after initializing every bean. So, if you have a logic that applies to all the beans, then you should use this interface. 

Inorder to use this interface, you have to do two things: 

1) Create a class which implements BeanPostProcessor interface and override the two methods.  
   
  ` public class MyClass implements BeanPostProcessor `
   `{ `
     `public Object postProcessAfterInitialization(Object bean, String beanName) throws BeanException`
     `{`
            `return bean; `
     `} `

     `public Object postProcessBeforeInitialization(Object bean, String beanName) throws BeanException`
     `{`
            `return bean; `
     `} `
  `} `


2) Define the PostProcessor bean in the configuration file. 
    
  ` <bean class="myfolder.MyClass" />`
 

**So basically the BeanPostProcessor can be used to do custom instantiation logic for several beans wheras the others are defined on a per bean basis.**