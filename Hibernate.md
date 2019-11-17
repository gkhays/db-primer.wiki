The `EntityManager` object represents the `JPA 2.0` way to go

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="2.1"
	xmlns="http://xmlns.jcp.org/xml/ns/persistence"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence
        http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd">
	<persistence-unit name="dbManager">
		<provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
		<class>org.gkh.db.AccessPoint</class>
		<properties>
			<property name="hibernate.dialect" value="org.hibernate.dialect.PostgreSQLDialect" />
			<property name="hibernate.connection.driver_class" value="org.postgresql.Driver" />
			<property name="hibernate.connection.url" value="jdbc:postgresql://localhost:5432/devices" />
			<property name="hibernate.connection.username" value="my_user" />
			<property name="hibernate.connection.password" value="my_password" />
			<!-- <property name="hibernate.flushMode" value="FLUSH_AUTO" /> -->
			<!-- <property name="hibernate.hbm2ddl.auto" value="update" /> // or value="create-drop" -->
			<property name="hibernate.show_sql" value="true" />
			<property name="hibernate.format_sql" value="true" />
		</properties>
	</persistence-unit>
</persistence>
```

## References

[The JPA 2.0 EntityManager vs. the Hibernate Session: Which one to use?](https://www.theserverside.com/news/2240186700/The-JPA-20-EntityManager-vs-the-Hibernate-Session-Which-one-to-use)
