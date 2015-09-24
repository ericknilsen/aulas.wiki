## Manual para criação de um serviço SOAP

### Configurando o ambiente

1) Baixe o Apache CXF 2.4.2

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