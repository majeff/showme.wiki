#summary tiles
#sidebar TableOfContents

= 前言 =

  樣板部分, 採用 tiles 耦合各部位 jsp
  主樣板放置 /cms/WebContent/WEB-INF/jsp/layout/ 
  各部分 jsp 放置 /cms/WebContent/WEB-INF/jsp/layout/include/

= 耦合設定 =
  * /cms/WebContent/WEB-INF/appServlet-servlet.xml
{{{
	<bean id="tilesConfigurer" class="org.springframework.web.servlet.view.tiles2.TilesConfigurer">
		<property name="definitions">
			<list>
				<value>/WEB-INF/conf/tiles.xml</value>
			</list>
		</property>
		 <!-- resolving preparer names as Spring bean definition names -->
		<property name="preparerFactoryClass" value="org.springframework.web.servlet.view.tiles2.SpringBeanPreparerFactory"/>
	</bean>
	<bean id="viewResolver" class="org.springframework.web.servlet.view.UrlBasedViewResolver">
		<property name="viewClass" value="org.springframework.web.servlet.view.tiles2.TilesView"/>
	</bean>
}}}
  * /cms/WebContent/WEB-INF/conf/tiles.xml

= 新增樣板 =
  * /cms/WebContent/WEB-INF/conf/tiles.xml
{{{
	<definition name="content.content.edit" extends="html">
		<put-attribute name="right" value="/WEB-INF/jsp/content/contentEdit.jsp"/>
		<put-attribute name="validatorName" value="content"/>
		<put-attribute name="moduleJS" value="content/edit.js"/>
	</definition>
}}}
    ** validatorName 選用, 若此頁需要作[Pattern_Validator validation]才附加. value 為 validation name 中設定之 formName
    ** moduleJS 選用, jsp 中不撰寫 javascript, 如需呼叫共用 function 放置 /js/common.js, 模組客製化 function 獨立設定於此欄 value