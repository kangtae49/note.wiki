# log4jdbc-log4j2
[http://log4jdbc.brunorozendo.com/](http://log4jdbc.brunorozendo.com/)

## pom.xml
```
<dependency>
    <groupId>org.bgee.log4jdbc-log4j2</groupId>
    <artifactId>log4jdbc-log4j2-jdbc4.1</artifactId>
    <version>1.16</version>
</dependency>
```
## xx.properties
```
jdbc.driverClassName=net.sf.log4jdbc.sql.jdbcapi.DriverSpy
jdbc.url=jdbc:log4jdbc:sqlserver://localhost:1433;databaseName=dbName
```
## log4jdbc.log4j2.properties
```
log4jdbc.spylogdelegator.name=net.sf.log4jdbc.log.slf4j.Slf4jSpyLogDelegator
```
## log4j.xml
```
	<logger name="jdbc.sqltiming" additivity="false">
		<level value="debug" />
		<appender-ref ref="console" />
	</logger> 
	<logger name="jdbc.sqlonly" additivity="false">
		<level value="off" />
		<appender-ref ref="console" />
	</logger>
	<logger name="jdbc.audit" additivity="false">
		<level value="off" />
		<appender-ref ref="console" />
	</logger> 
	<logger name="jdbc.resultset" additivity="false">
		<level value="off" />
		<appender-ref ref="console" />
	</logger>
```


