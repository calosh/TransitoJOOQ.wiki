## JOOQ

### Configuración 

1.  Crear un proyecto Maven

2.  Agregar Dependencias para Open Source Edition

```Maven
<dependency>
  <groupId>org.jooq</groupId>
  <artifactId>jooq</artifactId>
  <version>3.8.6</version>
</dependency>
<dependency>
  <groupId>org.jooq</groupId>
  <artifactId>jooq-meta</artifactId>
  <version>3.8.6</version>
</dependency>
<dependency>
  <groupId>org.jooq</groupId>
  <artifactId>jooq-codegen</artifactId>
  <version>3.8.6</version>
</dependency>
```

3.  Integrar la generación de código con Maven

```Maven
<plugin>

    <!-- Specify the maven code generator plugin -->
    <!-- Use org.jooq            for the Open Source edition
    org.jooq.pro        for commercial editions, 
    org.jooq.pro-java-6 for commercial editions with Java 6 support,
    org.jooq.trial      for the free trial edition -->
    <groupId>org.jooq</groupId>
    <artifactId>jooq-codegen-maven</artifactId>
    <version>3.8.6</version>

    <!-- The plugin should hook into the generate goal -->
    <executions>
        <execution>
            <goals>
                <goal>generate</goal>
            </goals>
        </execution>
    </executions>

    <!-- Manage the plugin's dependency. In this example, we'll use a PostgreSQL database -->
    <dependencies>
        <dependency>
            <groupId>postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <version>8.4-702.jdbc4</version>
        </dependency>
    </dependencies>

    <!-- Specify the plugin configuration.
    The configuration format is the same as for the standalone code generator -->
    <configuration>

        <!-- JDBC connection parameters -->
        <jdbc>
            <driver>org.postgresql.Driver</driver>
            <url>jdbc:postgresql://localhost/base_transito_jooq</url>
            <user>postgres</user>
            <password>utpl</password>
        </jdbc>

        <!-- Generator parameters -->
        <generator>
            <database>
                <name>org.jooq.util.postgres.PostgresDatabase</name>
                <includes>.*</includes>
                <excludes></excludes>
                <inputSchema>public</inputSchema>
            </database>
            <target>
                <packageName>org.jooq.util.maven.example</packageName>
                <directory>target/generated-sources/jooq</directory>
            </target>
        </generator>
    </configuration>
</plugin>
```

4.  Build with dependencies
5.  Crear una conexión

```Java
public static void main(String[] args) {
        String userName = "postgres";
        String password = "utpl";
        String url = "jdbc:postgresql://localhost/base_transito_jooq";

        // Connection is the only JDBC resource that we need
        // PreparedStatement and ResultSet are handled by jOOQ, internally
        try (Connection conn = DriverManager.getConnection(url, userName, password)) {

        }
        
    
        // For the sake of this tutorial, let's keep exception handling simple
        catch (Exception e) {
            e.printStackTrace();
        }
        
}
```
