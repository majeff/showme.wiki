#sidebar TableOfContents
= 初始環境設定 =

== 軟體安裝 ==
  * JDK7
  * Eclipse Java EE IDE (Indigo)
  * maven2(.21) [http://maven.apache.org/download.html maven download]
  * apache2(.2) [http://httpd.apache.org/download.cgi apache web download]
  * tomcat7(.0.27) [http://tomcat.apache.org/download-70.cgi tomcat download]
  * mysql5(.5) or postgresql

== Eclipse plug-ins ==
  * subclipse	http://subclipse.tigris.org/update_1.8.x
  * m2	[http://www.eclipse.org/m2e/download/ Web Site] [http://download.eclipse.org/technology/m2e/releases Update Sites]
  * m2-wtp [http://marketplace.eclipse.org/content/maven-integration-eclipse-wtp Web Site] [http://download.jboss.org/jbosstools/updates/m2eclipse-wtp/ Update Sites]

== Eclipse 環境設定 ==
  * Window / Preferences
    ** General / Workspace / Text file encoding: UTF-8
    ** Java / Build Path / Folders: Source folder name: src/main/java
    ** Java / Build Path / Folders: Output folder name: target
    ** Team / Ignored Resources / Ignore Patterns : (Add Pattern) .settings
    ** Team / Ignored Resources / Ignore Patterns : (Add Pattern) .classpath
    ** Team / Ignored Resources / Ignore Patterns : (Add Pattern) .project
  * [http://jeffma-show.googlecode.com/svn/wiki/codetemplates.xml Code Templates]
  * [http://jeffma-show.googlecode.com/svn/wiki/formater%20120%20base%20conventions.xml Formater]

== Apache 環境設定 ==
  * httpd.conf 增加
{{{
LoadModule jk_module modules/mod_jk.so

# Where to find workers.properties
JkWorkersFile		conf/workers.properties
# Where to put jk shared memory
JkShmFile			logs/mod_jk.shm
# Where to put jk logs
JkLogFile			logs/mod_jk.log
# Set the jk log level [debug/error/info]
JkLogLevel			info
# Select the timestamp log format
JkLogStampFormat	"[%a %b %d %H:%M:%S %Y] "
# Send servlet for context /examples to worker named cms
JkMount				/cms* cms

ProxyPass /js http://localhost/cms/js		connectiontimeout=5 timeout=30
ProxyPass /css http://localhost/cms/css		connectiontimeout=5 timeout=30
ProxyPass /images http://localhost/cms/images	connectiontimeout=5 timeout=30
}}}
  * workers.properties
{{{
# Define 1 real worker using ajp13
worker.list=cms, worker1

worker.cms.type=lb
worker.cms.balanced_workers=worker1

# Set properties for worker1 (ajp13)
worker.worker1.type=ajp13 
worker.worker1.host=localhost 
worker.worker1.port=8009 
worker.worker1.lbfactor=50 
worker.worker1.cachesize=10 
worker.worker1.cache_timeout=600 
worker.worker1.socket_keepalive=1 
worker.worker1.socket_timeout=300 
}}}

== 系統初始化 JUnit ==