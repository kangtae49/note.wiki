### dcevm
[http://dcevm.github.io/](http://dcevm.github.io/)
```
-XXaltjvm=dcevm -javaagent:D:\src\spring\hotswap-agent-1.3.0.jar
```


### springloaded
[https://github.com/spring-projects/spring-loaded](https://github.com/spring-projects/spring-loaded)
```
-javaagent:D:\src\spring\springloaded-1.2.5.RELEASE.jar -noverify
```

### reloadable="false"
```
<Context docBase="myprj" path="/" reloadable="false" source="org.eclipse.jst.jee.server:myprj"/></Host>
```
디버그모드로실행
