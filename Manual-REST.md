## Manual para criação de um serviço REST

1) Baixe o [Jersey 1.19 JAR bundle](http://repo1.maven.org/maven2/com/sun/jersey/jersey-bundle/1.19/jersey-bundle-1.19.jar) 

2) Baixe o [Jackson](http://mvnrepository.com/artifact/org.codehaus.jackson/jackson-mapper-asl/1.9.13)

3) Crie um Dynamic Web Project 

![](https://github.com/ericknilsen/aulas/blob/master/manuais/rest/rest01.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/rest/rest02.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/rest/rest03.png)


4) Adicione os jars do Jersey e do Jackson ao diretório WebContent/WEB-INF/lib

5) Crie a classe _br.unifor.restful.resources.HelloWorldResource_ 

```java
package br.unifor.restful.resources;

import javax.ws.rs.GET;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;

@Path("/helloworld")
public class HelloWorldResource {
    
    @GET
    @Produces("text/plain")
    public String showHelloWorld() {
        return "Olá mundo!";
    }
}
```

6) Introduza o seguinte mapeamento no arquivo web.xml

```xml
<context-param>
	<param-name>resteasy.scan</param-name>
	<param-value>true</param-value>
</context-param>	
	
<context-param>
	<param-name>resteasy.servlet.mapping.prefix</param-name>
	<param-value>/rest</param-value>
</context-param>

<listener>
	<listener-class>
		org.jboss.resteasy.plugins.server.servlet.ResteasyBootstrap
	</listener-class>
</listener>
	
<servlet>
	<servlet-name>resteasy-servlet</servlet-name>
	<servlet-class>
		org.jboss.resteasy.plugins.server.servlet.HttpServletDispatcher
	</servlet-class>
</servlet>
     
<servlet-mapping>
	<servlet-name>resteasy-servlet</servlet-name>
	<url-pattern>/rest/*</url-pattern>
</servlet-mapping>
```

7) Inicie o servidor de aplicação e acesse o link abaixo para ver a saída

[http://localhost:8080/ExemploRest/rest/helloworld](http://localhost:8080/ExemploRest/rest/helloworld) 