#sidebar TableOfContents

= 前言 =

  前端驗證與後端驗證，常常需要寫兩次，故採用 commons-validator 以設定方式，同步於前後端執行。

  耦合部分採用 springmodeules-validator 0.8

= 耦合設定 =
  * /cms/WebContent/WEB-INF/appServlet-servlet.xml
{{{
	<bean id="validatorFactory" class="org.springmodules.validation.commons.DefaultValidatorFactory">
		<property name="validationConfigLocations">
			<list>
				<value>/WEB-INF/conf/validation.xml</value>
				<value>/WEB-INF/conf/validator-rules.xml</value>
			</list>
		</property>
	</bean>

	<bean id="beanValidator" class="org.springmodules.validation.commons.DefaultBeanValidator">
		<property name="validatorFactory" ref="validatorFactory"/>
	</bean>
}}}
  * /cms/WebContent/WEB-INF/jsp/layout/include/main_head.jsp
{{{
<tiles:useAttribute name="validatorName" ignore="true"/>
<c:if test="${!empty validatorName}">
	<script type="text/javascript" src="/js/validator.common.js"></script>
	<script type="text/javascript" src="/js/validator.function.js"></script>
	<validator:javascript formName="${validatorName}" dynamicJavascript="true" staticJavascript="false" xhtml="true" cdata="false" />
</c:if>
}}}
  * /cms/WebContent/WEB-INF/conf/validation.xml
  * /cms/WebContent/WEB-INF/conf/validator-rules.xml
= 增加 validator rule =
  * 已有 validator
|| required || requiredif || validwhen|| minlength|| maxlength || 
|| mask || byte || short || integer || long || 
|| float || double || date || intRange || floatRange || 
|| doubleRange|| creditCard|| email|| url ||

= 設定 validation =
  * /cms/WebContent/WEB-INF/conf/validation.xml
{{{
	<form name="content">
		<field property="title" depends="required"/>
	</form>
}}}
  * /cms/WebContent/WEB-INF/conf/tiles.xml
{{{
	<definition name="content.content.edit" extends="html">
		<put-attribute name="right" value="/WEB-INF/jsp/content/contentEdit.jsp"/>
		<put-attribute name="validatorName" value="content"/>
	</definition>
}}}