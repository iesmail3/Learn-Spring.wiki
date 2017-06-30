A bean implementing **BeanFactoryPostProcessor** is called when all bean definitions will have been **loaded**, but no beans will have been **instantiated yet**.   This will let you have access to all the beans that you have defined in XML or that are annotated (scanned via component-scan).

A bean implementing **BeanPostProcessor** operate on** bean (or object) instances** which means that when the Spring IoC container instantiates a bean instance then BeanPostProcessor interfaces do their work.


Two Steps to create BeanFactoryPostProcessor 

### 1) Create a class which implements BeanFactoryPostProcessor 

`public class MyClass implements BeanFactoryPosrProcessor{ `

`public void postProcessbeanFactory(ConfigurableListBeanFactory beanFactory) throws BeansException{ `

     `System.out.println("Bean Factory Post Processor is called"); `
`}`
`}  `

### 2) Declare the class in Spring configuration file 

`<bean class="myFolder.MyClass" /> `

### PropertyPlaceHolderConfigurer

**PropertyPlaceHolderConfigurer** is an out of the box BeanFactoryPostProcessor provided by Spring. 


