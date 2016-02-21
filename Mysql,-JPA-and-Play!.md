# Mysql + JPA #


- JPA is blocking technology, not reactive at all. 
- Mysql is traditional SQL DB vendor.



## conf/application.conf ##

```java

db.default.driver=com.mysql.jdbc.Driver
db.default.url="jdbc:mysql://localhost:3306/SoaPresentation"
db.default.username=root
db.default.password=newlife
db.default.jndiName=DefaultDS
jpa.default=defaultPersistenceUnit
play.evolutions.db.default.enabled=true
```

## conf/META-INF/persistence.xml ##


```java

<persistence xmlns="http://java.sun.com/xml/ns/persistence"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
        version="2.0">

    <persistence-unit name="defaultPersistenceUnit" transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.ejb.HibernatePersistence</provider>
        <non-jta-data-source>DefaultDS</non-jta-data-source>
        <class>models.Friend</class>
        <properties>
            <property name="hibernate.dialect" value="org.hibernate.dialect.MySQL5Dialect"/>
            <property name="hibernate.hbm2ddl.auto" value="update"/>
            <property name="hibernate.show_sql" value="true"/>
            <property name="hibernate.format_sql" value="true"/>
        </properties>
    </persistence-unit>
</persistence>
```

## models/Friend.java ##


```java

package models;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import java.util.Random;

@Entity
public class Friend {

    @Id
    private long id;
    @Column
    private String name;
    @Column
    private String surname;

    // mock
    public Friend(long id) {
        this.id = id;
        this.name = "name" + new Random().nextInt(1234);
        this.surname = "surname" + new Random().nextInt(1234);
    }

    public Friend() { }

    // getters and setters
}

```


## Simple DAO layer for Friend entity ##



```java

package core;

import models.Friend;
import play.db.jpa.JPA;

import javax.persistence.EntityManager;
import javax.persistence.NoResultException;
import javax.persistence.Query;
import java.util.List;

public class BackendDao {

    public Friend selectOneFriend(Long id) {
        EntityManager em = JPA.em("default");
        Query q = em.createQuery("select f from Friend f where f.id=?1", Friend.class);
        q.setParameter(1, id);

        // its really "awesome" for JPA hibernate that if i dont have result
        // it punch to my face one big exception"
        Friend result = null;
        try {
            result = (Friend) q.getSingleResult();
        } catch (NoResultException ex) {
            // nothing needed here
        }
        em.close();
        return result;
    }

    public List<Friend> selectAllFriends() {
        EntityManager em = JPA.em("default");
        List<Friend> result = em.createQuery("SELECT e FROM Friend e").getResultList();
        em.close();
        return result;
    }


    public boolean addOneFriend(Friend friend) {
        EntityManager em = JPA.em("default");
        em.getTransaction().begin();
        em.persist(friend);
        em.getTransaction().commit();
        em.close();
        return true; //TODO not so good
    }

    public boolean deleteOneFriend(long id) {
        EntityManager em = JPA.em("default");
        em.getTransaction().begin();
        Query q = em.createQuery("delete from Friend f where f.id=?1");
        q.setParameter(1, id);
        int changed = q.executeUpdate();
        em.getTransaction().commit();
        em.close();
        return changed > 0;
    }

}

```

## Example of one functional dao call with Promise with error handling ##


```java

public class Application extends Controller {

    @Inject
    private BackendDao dao;

    public F.Promise<Result> selectOneFriend(long id) {
        return F.Promise.promise(() -> dao.selectOneFriend(id)) // non-blocking with F.Promise.promise
                .map((x) -> x == null ? "" : x)
                .map(Json::toJson)
                .map(jsonResponse -> (Result) ok(jsonResponse))
                .recover(t -> badRequest(t.getMessage() + "\n"));
    }
```

## build.sbt ##


```java

libraryDependencies ++= Seq(
  javaJpa,
  "mysql" % "mysql-connector-java" % "5.1.35",
  "org.hibernate" % "hibernate-core" % "4.2.3.Final",
  "org.hibernate" % "hibernate-entitymanager" % "4.2.3.Final"
)
```



## ./lib/{models}.jar ##

If we use dev mode (./activator run) is necessary to create jar file with all entities.
Its because play use your own Classloader and these entities doesnt see it. If we run application in prod mode jar is not needed.