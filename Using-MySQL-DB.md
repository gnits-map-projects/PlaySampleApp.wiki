This section will describe how to use MySQL from your Play app.

It assumes you already have a running projects use H2 DB.



1. Download MySQL  https://dev.mysql.com/downloads/mysql/ (download the DMG file)
2. Install the file and follow the instructions   
**NOTE! YOU MUST WRITE DOWN THE RANDOM ROOT PASSWORD GENERATED AND SHOWN DURING THE INSTALLATION**
3. Open System Preferences, there should be new option "MySQL" that lets you start and stop the DB
4. Download Sequel Pro (drag to Application folder)
5. Open the Sequel Pro and connect to the database
````
Select Socket tab
Name: localhost
Username: root 
Passwork: THE TEMP PASSWORD

Press connect
````
6. You need to change the temporary password do something permanent (have not tried this in Sequel Pro). DO NOT FORGET IT 
7. Create a database, e.g. "library"

You can continue creating the Book table and columns manually using Sequel Pro or we can let our Play add create the schema automatically when we start our server.

MySQL is installed, we create the library DB, time to update our Play app:
8. Update settings in "application.config"
````
# Default database configuration using MySQL database engine
default.driver=com.mysql.jdbc.Driver
default.url="jdbc:mysql://localhost/library"
default.username=root
default.password="YOUR DB ROOT PASSWORD"

NOTE! You need to remove the H2 configuration.
````
9. Update your "persistence.xml" file
````
<persistence xmlns="http://xmlns.jcp.org/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd"
             version="2.1">

    <persistence-unit name="defaultPersistenceUnit" transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
        <non-jta-data-source>DefaultDS</non-jta-data-source>
        <properties>
            <property name="javax.persistence.schema-generation.database.action" value="drop-and-create"/>
            <property name="hibernate.dialect" value="org.hibernate.dialect.MySQLDialect"/>
        </properties>
    </persistence-unit>

</persistence>
````
This will create your schema from your Entity annotations the first time the Play server is started.
10.
