## Criação de um serviço REST com Jersey no Weblogic

### Configuração do projeto:

1) Certifique-se de que o arquivo _com.sun.jersey.core_1.1.0.0_1-9.jar_ esteja na biblioteca do projeto. 

2) Crie a classe _br.gov.dataprev.resources.HelloWorldResource_ 

```java
package br.gov.dataprev.resources;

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

3) Inclua o mapeamento abaixo no arquivo _web.xml_:

```xml
  <servlet>
    <servlet-name>Jersey REST Service</servlet-name>
    <servlet-class>com.sun.jersey.spi.container.servlet.ServletContainer</servlet-class>
    <init-param>
      <param-name>com.sun.jersey.config.property.packages</param-name>
      <param-value>br.gov.dataprev.resources</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
  </servlet>
   
  <servlet-mapping>
    <servlet-name>Jersey REST Service</servlet-name>
    <url-pattern>/rest/*</url-pattern>
  </servlet-mapping>
```

4) Acesse a url do serviço:
http://localhost:7001/projeto-web/rest/helloworld

### Documentação da API REST: