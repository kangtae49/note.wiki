```
keytool -genkey -keyalg RSA -sigalg SHA256withRSA -alias SecureSign -keysize 2048 -keystore domain.jks
```

### Server.xml
```
    <Connector port="443" scheme="https" 
               maxThreads="150" SSLEnabled="true" keystoreFile="d:/util/domain.jks" keystorePass="123456"
sslProtocol="TLS">
    </Connector>
```
### pom.xml
```
		<dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-web</artifactId>
			<version>4.2.11.RELEASE</version>
		</dependency>
		<dependency>
		    <groupId>org.springframework.security</groupId>
		    <artifactId>spring-security-config</artifactId>
		    <version>4.2.11.RELEASE</version>
		</dependency>
```
### security-context.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<beans:beans xmlns="http://www.springframework.org/schema/security"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:beans="http://www.springframework.org/schema/beans"

	xsi:schemaLocation="http://www.springframework.org/schema/security http://www.springframework.org/schema/security/spring-security.xsd
		http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">

	<http auto-config="true" use-expressions="true" >
		<intercept-url pattern="/ssl/login.do" access="permitAll"  requires-channel="https"  />
		<form-login 
			login-page="/login/loginView.do"
			login-processing-url="/ssl/login.do"
		/>
		<logout invalidate-session="true"
			logout-url="/login/logout.do"
			logout-success-url="/" 
		/>

	</http>
	<authentication-manager />
</beans:beans>

```
### web.xml
```
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>
		/WEB-INF/spring/root-context.xml
		/WEB-INF/spring/security-context.xml
		</param-value>
	</context-param>

	<filter>
	    <filter-name>springSecurityFilterChain</filter-name>
	    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
	</filter>
	 
	<filter-mapping>
	    <filter-name>springSecurityFilterChain</filter-name>
	    <url-pattern>/ssl/*</url-pattern>
	</filter-mapping>
```