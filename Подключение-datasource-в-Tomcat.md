### 1. Положить в директорию lib jdbc драйвер postgresql 

### 2. Добавить в файл server.xml, в раздел **GlobalNamingResources** значение

`<Resource name="jdbc/watches" global="jdbc/watches" auth="Container"`
                  `type="javax.sql.DataSource" driverClassName="org.postgresql.Driver"`
                  `url="jdbc:postgresql://localhost:5432/watches"`
                  `username="<db_username>" password="<db_password>" maxTotal="20" maxIdle="10" maxWaitMillis="-1"`
        `/>
`

### 3. Добавить в файл context.xml, в раздел **Context** значение
`
<ResourceLink name="jdbc/watchesDB" global="jdbc/watches" auth="Container" type="javax.sql.DataSource"/>
`

### 4. В самом приложении получить коннект с помощью кода:
`
InitialContext context = new InitialContext();
DataSource dataSource = (DataSource) context.lookup("java:/comp/env/jdbc/watchesDB");
Connection connection = dataSource.getConnection();
`
