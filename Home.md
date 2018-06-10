security 
5.1 创建Java配置
5.1.1
`@EnableWebSecurity`
`public class WebSecurityConfig extends WebSecurityConfigurerAdapter {`

	`@Autowired`
	`public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {`
		`auth`
			`.inMemoryAuthentication()`
				`.withUser("李胜山").password("123456").roles("USER");`
	`}`
`}`
    只有在一个被@EnableWebSecurity, @EnableGlobalMethodSecurity，或者@EnableGlobalAuthentication注解的类中配置AuthenticationManagerBuilder，否则会有不可预知的后果。
5.1.2
如果你没有使用Spring MVC 或Spring，你需要传递 WebSecurityConfig 到超类来确保配置被使用
`public SecurityWebApplicationInitializer() {`
		`super(WebSecurityConfig.class);`
	`}`
使用Spring MVC 或Spring，它应该被加入到 getRootConfigClasses()
`@Override`
	`protected Class<?>[] getRootConfigClasses() {`
		`return new Class[] { WebSecurityConfig.class };`
5.2-5 登录，登出
        ` <input type="hidden"                        `
		`name="${_csrf.parameterName}"`
		`value="${_csrf.token}"/>//`


`protected void configure(HttpSecurity http) throws Exception {`
	`http`
		`.authorizeRequests()`
                        `.antMatchers("/resources/**", "/signup", "/about").permitAll() //允许指定url不用权限验证               `
			`.antMatchers("/admin/**").hasRole("ADMIN")//只有ROLE_ADMIN的角色才可以访问指定URL                                      `
			`.antMatchers("/db/**").access("hasRole('ADMIN') and hasRole('DBA')") //同时具有 "ROLE_ADMIN" 和 "ROLE_DBA"`
			`.anyRequest().authenticated()//尚未匹配的的所有请求都需要用户被认证`
			`.and()//相当于结束标签`
		`.formLogin()//允许用户进行基于表单的认证`
			`.loginPage("/login")//指定登录页的路径`
			`.permitAll()// 允许所有用户访问登陆页  `
                        `.and()`
                `.logout()    //提供注销支持   `
                        `//设置触发注销操作的URL (默认是/logout). 如果CSRF内启用（默认是启用的）的话这个请求的方式被限定为POST。                                `
			`.logoutUrl("/my/logout")      `
                        `//注销之后跳转的URL。默认是/login?logout。                                           `
			`.logoutSuccessUrl("/my/index")`
                         `// 让你设置定制的 LogoutSuccessHandler。如果指定了这个选项那么logoutSuccessUrl()的设置会被忽略。                                       `
			`.logoutSuccessHandler(logoutSuccessHandler)    `
                         `//  指定是否在注销时让HttpSession无效。 默认设置为 true。`
			`.invalidateHttpSession(true)`
                         `// 添加一个LogoutHandler.默认SecurityContextLogoutHandler会被添加为最后一个LogoutHandler。                                            `
			`.addLogoutHandler(logoutHandler) `
                        `// 允许指定在注销成功时将移除的cookie。                                       `
			`.deleteCookies(cookieNamesToClear)                                       `
			`.and()	`
		`.httpBasic();//允许用户使用HTTP基于验证进行认证`
`}`
5.6 验证
  .inMemoryAuthentication()//内存中的验证
  .jdbcAuthentication()//基于jdbc的验证
			.dataSource(dataSource)
			.withDefaultSchema()
.ldapAuthentication()//基于LDAP的验证
			.userDnPatterns("uid={0},ou=people")
			.groupSearchBase("ou=groups");
5.7 多个HttpSecurity
  @Order注解用来指定个哪一个WebSecurityConfigurerAdapter更优先。没有指定@Order默认会被放到最后
5.8
在任何使用@Configuration的实例上，使用@EnableGlobalMethodSecurity注解来启用基于注解的安全性。
@EnableGlobalMethodSecurity(securedEnabled = true)
@Secured("IS_AUTHENTICATED_ANONYMOUSLY")
5.10
如果你想在filterSecurityPublishAuthorizationSuccess里配置FilterSecurityInterceptor属性，你可以想下面一样：

`@Override`
`protected void configure(HttpSecurity http) throws Exception {`
	`http`
		`.authorizeRequests()`
			`.anyRequest().authenticated()`
			`.withObjectPostProcessor(new ObjectPostProcessor<FilterSecurityInterceptor>() {`
				`public <O extends FilterSecurityInterceptor> O postProcess(`
						`O fsi) {`
					`fsi.setPublishAuthorizationSuccess(true);`
					`return fsi;`
				`}`
			`});`
`}`

