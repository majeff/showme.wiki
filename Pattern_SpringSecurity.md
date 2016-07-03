#summary spring security
#sidebar TableOfContents

= 前言 =

  使用 spring security 控管權限設定，客製化 UserDetailsAuthenticationProvider 以便密碼錯誤多次鎖定，並記錄登陸 IP。

  增加 SidebarSecurityFilter 檢核 URL Pattern，減少 security:intercept-url 設定，避免因為功能新增而修改 applicationContext-security.xml

= 耦合設定 =
  ** /cms/WebContent/WEB-INF/web.xml
{{{
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>
			/WEB-INF/conf/applicationContext.xml
			/WEB-INF/conf/applicationContext-security.xml
			/WEB-INF/conf/servlet-*.xml
			/WEB-INF/conf/remote-*.xml
			classpath*:conf/applicationContext-*.xml</param-value>
	</context-param>

	<filter>
		<filter-name>springSecurityFilterChain</filter-name>
		<filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
	</filter>
	<filter-mapping>
		<filter-name>springSecurityFilterChain</filter-name>
		<url-pattern>/*</url-pattern>
	</filter-mapping>
}}}
  ** /cms/WebContent/WEB-INF/conf/applicationContext-security.xml

= 權限設定 =
  ** com.showmoney.core.account.entity.Sidebar