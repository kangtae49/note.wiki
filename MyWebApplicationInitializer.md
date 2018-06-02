```java
package com.kt.mail.config;

import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.ServletRegistration;

import org.springframework.web.WebApplicationInitializer;
import org.springframework.web.context.support.AnnotationConfigWebApplicationContext;
import org.springframework.web.context.support.XmlWebApplicationContext;
import org.springframework.web.servlet.DispatcherServlet;

public class MyWebApplicationInitializer implements WebApplicationInitializer {

	@Override
	public void onStartup(ServletContext servletContext) throws ServletException {
		System.out.println("Starup ...");
		
		
		/*
			<context-param>
				<param-name>contextConfigLocation</param-name>
				<param-value>
					/WEB-INF/spring/root-context.xml
					/WEB-INF/spring/security.xml
				</param-value>
			</context-param>
		 */
		
		String contextConfigLocation = String.join("\n",
			"/WEB-INF/spring/root-context.xml",
			"/WEB-INF/spring/security.xml"
		);
		servletContext.setInitParameter("contextConfigLocation", contextConfigLocation);
		
		/*
			<servlet>
				<servlet-name>appServlet</servlet-name>
				<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
				<init-param>
					<param-name>contextConfigLocation</param-name>
					<param-value>/WEB-INF/spring/appServlet/servlet-context.xml</param-value>
				</init-param>
				<load-on-startup>1</load-on-startup>
			</servlet>
				
			<servlet-mapping>
				<servlet-name>appServlet</servlet-name>
				<url-pattern>/</url-pattern>
			</servlet-mapping>
		 */
		
        XmlWebApplicationContext appContext = new XmlWebApplicationContext();
        appContext.setConfigLocation("/WEB-INF/spring/appServlet/servlet-context.xml");

        ServletRegistration.Dynamic registration = servletContext.addServlet("appServlet", new DispatcherServlet(appContext));
        registration.setLoadOnStartup(1);
        registration.addMapping("/");
		
	}

}

```