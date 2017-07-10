### 1) Required Dependencies in POM.xml 

`<dependency>`
            `<groupId>org.springframework</groupId>`
            `<artifactId>spring-context</artifactId>`
            `<version>4.1.4.RELEASE</version>`

`</dependency>`
        
`<dependency>`

            `<groupId>org.springframework.security</groupId>`
            `<artifactId>spring-security-core</artifactId>`
            `<version>3.1.4.RELEASE</version>`
        
`</dependency>`

 `<dependency>`

            `<groupId>org.springframework.security</groupId>`
            `<artifactId>spring-security-web</artifactId>`
            `<version>3.1.4.RELEASE</version>`
        
`</dependency>`
 
`<dependency>`

            `<groupId>org.springframework.security</groupId>`
            `<artifactId>spring-security-config</artifactId>`
            `<version>3.1.4.RELEASE</version>`
        
`</dependency>`



### 2) web.xml 

    ` <filter>`
        `<filter-name>springSecurityFilterChain</filter-name>`
        `<filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>`
    `</filter>`
    `<filter-mapping>`
        `<filter-name>springSecurityFilterChain</filter-name>`
        `<url-pattern>/*</url-pattern>`
    `</filter-mapping>`


**What are Servlet Filters?**

The filter can intercept requests before they reach the target servlet. You can implement common functionality, like authorization, in servlet filters. Once implemented, you can configure the filter in your web.xml to be applied to a specific servlet, specific request url patterns or all url patterns.

Your servlet container creates instances of Filters declared in web.xml and calls them at appropriate times (i.e., when servicing servlet requests). Now if you are like most of the Dependency Injection (DI) fans, you would likely say that creation of instances is what my DI framework (Spring) does better. Can't I get my servlet filters created with Spring so they are amenable to all DI goodness?  That's where DelegatingFilterProxy comes in. 

** DelegatingFilterProxy ** is an impelmentation of the javax.servlet.Filter interface provided by Spring Framework. Once you configure DelegatingFilterProxy in web.xml, you can declare the actual beans that do the filtering in your spring configuration. This way, Spring creates the instances of beans that do the actual filtering, and you can use DI to configure these beans.

he DelegatingFilterProxy is a Filter as it was explained above, whose goal is "delegating to a Spring-managed bean that implements the Filter interface", that is, it finds a bean ("target bean" or "delegate") in your Spring application context and invokes it. How is it possible? Because this bean implements javax.servlet.Filter, its doFilter method is called.

Which bean is called? the DelegatingFilterProxy "Supports a "targetBeanName" [...], specifying the name of the target bean in the Spring application context."

Here is the magic: there's a new element for configuring the security, something like

`<http auto-config="true" use-expressions="true"> `

Above code will be in the application context. 
