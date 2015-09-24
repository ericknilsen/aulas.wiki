## Manual para criação de um serviço SOAP

### Configurando o ambiente

1) Baixe o Apache [CXF 2.4.2](http://archive.apache.org/dist/cxf/2.4.2/apache-cxf-2.4.2.zip)

2) Descompacte o arquivo

3) Adicione a biblioteca em Window => Preferences

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap01.png)


### Criando o serviço

1) Crie um Dynamic Web Project

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap02.png) 

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap03.png) 

2) Crie a classe br.unifor.t017.ws.HelloService

```java
package br.unifor.t017.ws;

public class HelloService {    
	public String getVersion() {
    		return "1.0";
	}
 
	public String hello(String user) {
    		return "Hello " + user + "!";
	}
}
```

3) Transforme a classe HelloService.java em um serviço Web

* Botão direito em cima da classe => Web Services => Create Web Service
* Selecione Web service runtime 

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap04.png) 

* Troque para Apache CXF 2.x
* Selecione o JBOSS

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap05.png) 

4) A nova estrutura do projeto deve ser:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap06.png) 

5) Acesse [http://localhost:8080/WSProj/services](http://localhost:8080/WSProj/services) para ver a listagem dos servços. 
O WSDL do serviço criado pode ser acessado em: [http://localhost:8080/WSProj/services/HelloServicePort?wsdl](http://localhost:8080/WSProj/services/HelloServicePort?wsdl)


### Criando um cliente para consumir o serviço

1) Crie um Dynamic Web Project

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap07.png) 

1.1) O cliente deve estar em um projeto EAR diferente do serviço

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap08.png) 

2) Selecione o projeto cliente e crie um novo Web Service Client

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap09.png)

3) Selecione o serviço top down, insira o endereço do WSDL em service definition e selecione Apache CXF 2.x em web service runtime

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap10.png)

4) Adicione uma classe para acessar os métodos do serviço

```java
import org.apache.cxf.interceptor.LoggingInInterceptor;
import org.apache.cxf.interceptor.LoggingOutInterceptor;
import org.apache.cxf.jaxws.JaxWsProxyFactoryBean;

import br.unifor.t017.ws.HelloService;

public class Main {
    public static void main(String[] args) {
          JaxWsProxyFactoryBean factory = new JaxWsProxyFactoryBean();

          factory.setServiceClass(HelloService.class);
          factory.setAddress("http://localhost:8080/WSProj/services/HelloServicePort?wsdl");
          factory.getInInterceptors().add(new LoggingInInterceptor());
          factory.getOutInterceptors().add(new LoggingOutInterceptor());
          HelloService client = (HelloService) factory.create();
          System.out.println(client.hello("Mundo")); 
    }
}
```


A saída deve ser algo parecido com:

```
ID: 1
Response-Code: 200
Encoding: UTF-8
Content-Type: text/xml;charset=UTF-8
Headers: {Content-Length=[215], content-type=[text/xml;charset=UTF-8], Date=[Mon, 21 Sep 2015 17:19:11 GMT], Server=[Apache-Coyote/1.1]}
Payload: <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"><soap:Body><ns2:helloResponse xmlns:ns2="http://ws.t017.unifor.br/"><return>Hello Mundo!</return></ns2:helloResponse></soap:Body></soap:Envelope>
--------------------------------------
Hello Mundo!
```