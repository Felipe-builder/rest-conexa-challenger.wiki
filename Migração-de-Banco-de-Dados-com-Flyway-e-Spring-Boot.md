# Documentação de Migração de Banco de Dados com Flyway e Spring Boot

## Introdução
O Flyway é uma ferramenta de migração de banco de dados que permite evoluir seu esquema de banco de dados de maneira fácil e consistente.

Neste documento, abordaremos como usar o Flyway em conjunto com um projeto Spring Boot para realizar migrações de banco de dados.

## Configuração
### Dependências Maven
Certifique-se de ter as dependências corretas em seu arquivo pom.xml:

```xml
<dependencies>
    <!-- Outras dependências -->
    <dependency>
        <groupId>org.flywaydb</groupId>
        <artifactId>flyway-core</artifactId>
    </dependency>
    <!-- Outras dependências -->
</dependencies>
```

Adicione o pluging
```xml
<build>
    <plugins>
        <!-- Outros plugins -->
	<plugin>
	   <groupId>org.flywaydb</groupId>
	   <artifactId>flyway-maven-plugin</artifactId>
	   <configuration>
	      <url>jdbc:mysql://localhost:3306/rest-conexa-challenger?useTimezone=true&amp;serverTimezone=UTC&amp;useSSL=false</url>
	      <user>root</user>
	      <password>admin123</password>
	         </configuration>
		 <dependencies>
		    <dependency>
		       <groupId>com.mysql</groupId>
		       <artifactId>mysql-connector-j</artifactId>
		       <version>${mysql.connect.version}</version>
		       <exclusions>
		          <exclusion>
			     <artifactId>slf4j-api</artifactId>
			     <groupId>org.slf4j</groupId>
			  </exclusion>
		       </exclusions>
		    </dependency>
		 </dependencies>
	</plugin>
   </plugins>
</build>
```


### Configuração do application

Adicione as configurações do banco de dados em seu arquivo application.properties:
```properties
# outras configs

spring.flyway.locations=classpath:db/migration
spring.flyway.url=jdbc:mysql://db:3306/
spring.flyway.schemas=docker_from_zero_to_mastery_java
spring.flyway.user=root
spring.flyway.password=docker
```

Adicione as configurações do banco de dados em seu arquivo application.yml:

```yml
spring:
  # outras configs...
  # adicione estes abaixos
  flyway:
    url: jdbc:mysql://localhost:3306/
    schemas: rest-conexa-challenger
    user: root
    password: admin123
    locations: classpath:db/migration

```

## Executando Migrações
### Via Maven
Para executar as migrações usando o Maven, utilize o seguinte comando dentro do terminal na pasta do projeto:

```bash
mvn flyway:migrate
```

## Maven Package e Spring Boot Run
Você também pode incorporar a execução das migrações ao empacotamento do projeto e à inicialização do Spring Boot:

```bash
mvn clean package spring-boot:run -DskipTests
```

Este comando limpa o projeto, o empacota e, em seguida, inicia a aplicação Spring Boot, executando automaticamente as migrações do Flyway.

## Conclusão
Este documento abordou o básico da configuração e execução de migrações de banco de dados usando o Flyway com o Spring Boot. Certifique-se de ajustar as configurações conforme necessário para o seu ambiente.

Para obter mais informações, consulte a documentação oficial do [Flyway](https://flywaydb.org/documentation/).
