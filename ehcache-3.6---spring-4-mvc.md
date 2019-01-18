## pom.xml
```
	    <dependency>
    	        <groupId>org.springframework</groupId>
		<artifactId>spring-context-support</artifactId>
		<version>${org.springframework-version}</version>
	    </dependency>
	    <dependency>
	        <groupId>org.ehcache</groupId>
	        <artifactId>ehcache</artifactId>
	        <version>3.6.1</version>
	    </dependency> 
	    
	    <dependency>
	        <groupId>javax.cache</groupId>
	        <artifactId>cache-api</artifactId>
	        <version>1.1.0</version>
	    </dependency>
```
## ehcache.xml
```
<config
    xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'
    xmlns='http://www.ehcache.org/v3'  
    xmlns:jsr107='http://www.ehcache.org/v3/jsr107'>  

	<service>
    <jsr107:defaults enable-management="false" enable-statistics="true"/>
  </service>

  <cache alias="orders">
    <resources>
      <heap unit="entries">2000</heap>
    </resources>
  </cache>
</config>
```

## servlet-context.xml
```
	<cache:annotation-driven cache-manager="ehCacheManager" />
 
	<beans:bean id="ehCacheManager" class="org.springframework.cache.jcache.JCacheCacheManager">
	    <beans:property name="cacheManager">
	    	<beans:bean class="org.springframework.cache.jcache.JCacheManagerFactoryBean">
	    		<beans:property name="cacheManagerUri" value="classpath:ehcache.xml"/>
	    	</beans:bean>
	    </beans:property>
	</beans:bean>
```
