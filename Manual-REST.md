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
<servlet>
   <servlet-name>Jersey REST</servlet-name>   
   <servlet-class>
        com.sun.jersey.spi.container.servlet.ServletContainer
   </servlet-class>
   <load-on-startup>1</load-on-startup>
</servlet>

<servlet-mapping>
   <servlet-name>Jersey REST</servlet-name>
   <url-pattern>/rest/*</url-pattern>
</servlet-mapping>

<context-param>
   <param-name>resteasy.scan</param-name>
   <param-value>false</param-value>
</context-param>

<context-param>
   <param-name>resteasy.scan.providers</param-name>
   <param-value>false</param-value>
</context-param>

<context-param>
   <param-name>resteasy.scan.resources</param-name>
   <param-value>false</param-value>
</context-param>
```


7) Inicie o servidor de aplicação e acesse o link abaixo para ver a saída

[http://localhost:8080/ExemploRest/rest/helloworld](http://localhost:8080/ExemploRest/rest/helloworld) 