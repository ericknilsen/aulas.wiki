## Manual para criação de um serviço SOAP

1. Baixe o Apache CXF 2.4.2

2. Descompacte o arquivo

3. Adicione a biblioteca em Window => Preferences

![](https://github.com/ericknilsen/aulas/blob/master/manuais/soap/img/soap01.png)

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