# ORM'S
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
![Generated Sources](https://lh3.googleusercontent.com/P5LKeVsL4gFd09hBWUtMhZRwH2rooyrj5jY8OpvZ0d4SOoaq55ALFhh--U--PMXXKL99qhlK9eLfrAb_wzhyFophUlQkvjBMYXVfTPnb7rspLDgztU_N6gWj41EleC4NRhz6Y3TnL-JYaJGR5zeBwtFWYbkfRFBg45VCPlWu-ey0XNPQR8sKskjPrdDg47yQ2__TxqxxGKEpWgeEQuylUjnbrTj6-2tGbmKeUUYvwYV_kNfoL-ERoaCZvxxNUbiOUWLyqjJW7YNouN28q4RC5AAmO6Ne57sqgL-zlztpEZk8r42TJRT1fRuxCPODKev2xu7pU218PLdd5mRcTzonfyHnWUGpsH1HCQ5vl84rrTK4l0_qE4ZLC9UWGYf_uhwK3POMszqWe2ghhbHVVaJK88M0_MOLFhoZvoS-d5Kcwxi5AHs2_mVi64YQ1QVTKQLZfhFPxc5XM_XivbKo-FKTPLA6XQqGGF6w1JXIaLwEuumIx6fPS43BXh6Erq2RAIE5Bb1weLArnzQcc7DgFyAtC7eJt7kK5fbj9ykzFtuFPt0OZ0x-lIocC79O4yiyI6_gGhipcUVnqQbt2e3pec3qa2FlwICYqou9Oiof8a8npATwglIm=w400-h396-no)

5.  Crear una conexión
```Java
public static void main(String[] args) {
        String userName = "postgres";
        String password = "utpl";
        String url = "jdbc:postgresql://localhost/base_transito_jooq";

        // Connection is the only JDBC resource that we need
        // PreparedStatement and ResultSet are handled by jOOQ, internally
        try (Connection conn = DriverManager.getConnection(url, userName, password)) {
            DSLContext create = DSL.using(conn, SQLDialect.POSTGRES);
        }
        
        // For the sake of this tutorial, let's keep exception handling simple
        catch (Exception e) {
            e.printStackTrace();
        }
        
}
```

6. CRUD
6.1 SELECT
```Java
Result<Record> result = create.select().from(VEHICULOS).fetch();

for (Record r : result) {
    Integer id = r.getValue(VEHICULOS.IDCLASEV);
    String placa = r.getValue(VEHICULOS.PLACA);
    String marca = r.getValue(VEHICULOS.MARCA);

    System.out.println("ID: " + id + " Placa: " + placa + " Marca: " + marca);
}
```