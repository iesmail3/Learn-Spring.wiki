1) LoginController.java 

`@Controller`
`public class LoginController {`

    `@RequestMapping("/login")`
    `public String login(@RequestParam (value="error", required = false) String error,`
                        `@RequestParam (value="logout", required = false) String logout, Model model`
                        `) {`

        `if(error != null) {`
            `model.addAttribute("error", "Invalid username and password!");`
        `}`

        `if(logout!= null) {`
            `model.addAttribute("msg", "You have been logged out successfully.");`
        `}`

        `return "login";`
    `}`
`}`


Any request that starts with /admin/ is directed to this controller. The controller then returns the login view. 

In the login view, there is a field for username and password. If a user does not enter correct credentials, then an "error" parameter is being initialized based on our applicationcontext settings: 

`<security:http auto-config="true">`
        `<security:intercept-url pattern="/admin/**" access="ROLE_USER" />`
        `<security:form-login`
            `login-page="/login"`
            `default-target-url="/admin/"`
           ** `authentication-failure-url="/login?error"`**
            `username-parameter="username"`
            `password-parameter="password" />`
        `<security:logout`
            `logout-success-url="/login?logout" />`
    `</security:http>`

Once the submit button is clicked, the LoginController checj if the "error" attribute is null or not. This time, it is not null and hence it initializes error variable with a message. The login.jsp pge has below JSTL  code: 

 `<c:if test="${not empty error}">`
                    `<div class="error" style="color: #ff0000;">${error}</div>`
  `</c:if>`

This code will be executed this time because "error" variable is not null. 