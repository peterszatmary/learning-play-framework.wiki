Spring + JPA with Play!


* **jndiName** application.conf=>db.default.jndiName="someJndiName" sa musi rovnat 

persistence.xml => 


```xml
<non-jta-data-source>someJndiName</non-jta-data-source>
```

* **jpaName** application.conf=>jpa.default="someJpaName" sa musi rovnat

persistence.xml => 

```xml
<persistence-unit name="someJpaName" transaction-type="RESOURCE_LOCAL">
```

* editovat subor **build.sbt**

```scala
libraryDependencies ++= Seq(
  javaCore,
  javaJpa,
  "org.springframework" % "spring-context" % "4.1.6.RELEASE",
  "javax.inject" % "javax.inject" % "1",
  "org.springframework.data" % "spring-data-jpa" % "1.3.2.RELEASE",
  "org.springframework" % "spring-expression" % "4.1.6.RELEASE",
  "org.hibernate" % "hibernate-entitymanager" % "3.6.10.Final",
  "mysql" % "mysql-connector-java" % "5.1.18",
  "org.mockito" % "mockito-core" % "1.9.5" % "test"
```

* editovat subor **application.conf**


```scala
db.default.driver=com.mysql.jdbc.Driver
db.default.url="jdbc:mysql://localhost:3306/test"
db.default.user=root
db.default.pass="anarchitekt"
db.default.jndiName=DefaultDS

jpa.default=defaultPersistenceUnit

logger.play=INFO
logger.org.springframework=TRACE
```


* editovat subor **persistence.xml**

```xml
  <persistence-unit name="defaultPersistenceUnit" transaction-type="RESOURCE_LOCAL">
    <provider>org.hibernate.ejb.HibernatePersistence</provider>
    <non-jta-data-source>DefaultDS</non-jta-data-source>
    <properties>
      <!-- tu je dialect pre MYSQL databazu-->
      <property name="hibernate.dialect" value="org.hibernate.dialect.MySQL5Dialect"/>
      <property name="hibernate.hbm2ddl.auto" value="update"/>
      <property name="hibernate.show_sql" value="true"/>
      <property name="hibernate.format_sql" value="true"/>
    </properties>
```
