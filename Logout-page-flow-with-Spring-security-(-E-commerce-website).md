Once a user is logged in, the admin.js will show the logout button based on the JSTL code below: 

`  <c:if test="${pageContext.request.userPrincipal.name != null}">`
            `<h2>`
                `Welcome: ${pageContext.request.userPrincipal.name} | <a href="<c:url`
                `value="/j_spring_security_logout" />">Logout</a>`
            `</h2>`
        `</c:if>`

Check to see if username is not null ( which will be true because of succesful login). Then show the Logout link. The value param is the Spring Security Configuration which is in the AppContenxt. Upon clicking the Logout button, the login page will be displayed with a message which "You have been logged out successfully". This is because once you click on the logout link, the applocationcontext has pre-configured the URL which should be executed. 

`<security:logout`
            `logout-success-url="/login?logout" />`

This invokes the LoginController class, which checks to see if the logout parameter is null or not. In this case, it is not null. Hence, the msg attribute is populated with the logout message. Then, then Login view is rendered. The view already contains a JSTL code which sould be displayed if the logout attribute is not null: 

`<c:if test="${not empty msg}">`
                `<div class="msg">${msg}</div>`
            `</c:if>`