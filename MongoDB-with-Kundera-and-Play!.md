# MongoDB + [Kundera](https://github.com/impetus-opensource/Kundera) + Play #

**Mongo DB** : document oriented nosql database.
**[Kundera](https://github.com/impetus-opensource/Kundera/wiki/Getting-Started-in-5-minutes)** : "Polyglot Object Mapper" with a JPA interface. (or you can use Hibernate 5 and above)

The key motivation was have standard JPA layer (Kundera) with nosql database (Mongo DB), because you will have ability to change in future Mongo DB to standard DB vendor without big changes in your Kundera/JPA layer.


## Subor conf/META-INF/persistence.xml. ##

```
#!xml


<persistence xmlns="http://java.sun.com/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
             version="2.0">
    <persistence-unit name="persintenceUnitName">
        <provider>com.impetus.kundera.KunderaPersistence</provider>
        <class>models.User</class>
        <exclude-unlisted-classes>true</exclude-unlisted-classes>
        <properties>
            <property name="kundera.nodes" value="localhost" />
            <property name="kundera.port" value="27017" />
            <property name="kundera.keyspace" value="non-reactive-mongo-db" /><!-- DB name -->
            <property name="kundera.dialect" value="mongodb" />
            <property name="kundera.client.lookup.class" value="com.impetus.client.mongodb.MongoDBClientFactory" />
            <property name="kundera.cache.provider.class" value="com.impetus.kundera.cache.ehcache.EhCacheProvider" />
            <property name="kundera.cache.config.resource" value="/ehcache-test.xml" />
        </properties>
    </persistence-unit>
</persistence>
```

## Subor build.sbt ##


```
#!scala


// adding new repositories
resolvers += "Kundera" at "https://oss.sonatype.org/content/repositories/releases"
resolvers += "Riptano" at "http://mvn.riptano.com/content/repositories/public"
resolvers += "Kundera missing" at "http://kundera.googlecode.com/svn/maven2/maven-missing-resources"
resolvers += "Scale 7" at "https://github.com/s7/mvnrepo/raw/master"


libraryDependencies ++= Seq(
  ...
  "com.impetus.client" % "kundera-mongo" % "2.9"
)

```

## Entita User ##


```
#!java

package models;
 
import javax.persistence.*;
import java.util.Date;
 
@Entity
@Table(name = "user", schema = "non-reactive-mongo-db@persintenceUnitName")
// format = keyspace@persistenceunitname
public class User {
 
    @Id @GeneratedValue(strategy = GenerationType.AUTO) // v mongo db moze byt iba AUTO, TABLE nie je podporovane
 
    @Column(name="ID")
    private String id; // v mongo db musi byt string, s UUID som neskusal
 
    @Column(name="name")
    private String name;
 
    @Column(name = "age")
    private Integer age;
 
    @Column(name = "birth")
    private Date birth;
 
    // ... settery a gettery su vynechane len pre ucely clanku
 
    @Override
    public String toString() {
        return "User{" +
                "id='" + id + '\'' +
                ", name='" + name + '\'' +
                ", age=" + age +
                ", bithd=" + birth +
                '}';
    }
}
```


## Metoda do controllera ##


```
#!java

public class Application extends Controller {
 
    public Result index() {
        return ok(index.render("Your new application is ready."));
    }
 
    public Result users() {
        DataService dataService = new DataService();
        List<User> users = dataService.usersFindAll();
 
        StringBuilder str = new StringBuilder();
        for (int i = 0; i < users.size(); i++) {
            str.append(users.get(i));
        }
 
        return ok(
                "MONGO DB WITH KUNDERA ON PLAY FRAMEWORK !\n\n" +
                "We find in our Mongo DB through Kundera " + users.size() + " users.\n\n\n" +
                str.toString());
    }
}
```

## Layer navyse ##


```
#!java


package core.services;
 
import models.User;
 
import javax.persistence.EntityManager;
import javax.persistence.EntityManagerFactory;
import javax.persistence.Persistence;
import javax.persistence.Query;
import java.util.List;
 
/**
 * Created by nue on 31.8.2015.
 * Mongo DB with Kundera = JPA specification on no sql document oriented DB
 *
 */
public class DataService {
 
    private static EntityManagerFactory emf = Persistence.createEntityManagerFactory("persintenceUnitName");
 
    public List<User> usersFindAll() {
        EntityManager em = emf.createEntityManager();
        Query query = em.createQuery("SELECT e FROM User e");
        List<User> result = query.getResultList();
        for (int i = 0; i < result.size(); i++) {
            System.out.println(result.get(i));
        }
        em.close();
        return result;
    }
}
```



## ./lib/{models}.jar ##

Ak bezime v development mode (./activator run) je nutne vytvoril jar so vsetkymi entitami . Pretoze play pouziva vlastny Classloader a tieto entity nevidi.
Ak spustate aplikaciu v production mode tento krok nie je potrebny (./activator stage).