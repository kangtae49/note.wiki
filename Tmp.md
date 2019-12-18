## application.yml
```
server:
  servlet:
    context-path: /
  spring:
    profiles:
      active:
      - default
```
## application-default.yml
```
server
  port: 1111
spring
  profiles: default
  datasource:
    hikari
      dev
        jdbc-url:
        username:
        password:
        driver-class-name:
    
```
```
-Djasypy.encryptor.password=
@EnableEncryptableProperties


```
```
UserService implementation UserDetailService

loadUserByUsername

return new User
```
```
EnableWebSecurity
SpringSecurityConfig extends WebSecurityConfigurerAdapter
configure WebSecurity
  web.ignoring antMatchers /static/**

configure HttpSecurity
  http.cors().and()
  .authorizeRequests
  .anyRequest authenticated
  .and
  .formLogin
    .loginPage
    .defaultSuccessUrl
    .permitAll
    .and
  .logout
    .logoutUrl

configure AuthenticationManagerBuilder
  auth.userDetailService(userServicr).passwordEncoder(passwordEncoder())

BCryptPasswordEncoder
```
