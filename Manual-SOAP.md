## Manual para criação de um serviço SOAP

### Configurando o ambiente

1. Baixe o Apache CXF 2.4.2

2. Descompacte o arquivo

3. Adicione a biblioteca em Window => Preferences

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap01.png)


### Criando o serviço

1. Crie um Dynamic Web Project 
2. Crie a classe br.unifor.t017.ws.HelloService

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

3. Transforme a classe HelloService.java em um serviço Web

* Botão direito em cima da classe => Web Services => Create Web Service
* Selecione Web service runtime 

