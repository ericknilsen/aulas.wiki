## Manual: criando uma aplicação em JSF


1) Crie um Dynamic Web Project chamado MóduloWeb

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jsf/jsf01.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jsf/jsf02.png)

1.1) Adicione o *.xhtml nos mapeamentos

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jsf/jsf03.png)

2) Para testar as configurações, crie uma página chamada welcome.xhtml na pasta /WebContent, com o seguinte conteúdo

```xml
<?xml version="1.0" encoding="UTF-8"?>

<html xmlns="http://www.w3.org/1999/xhtml"
    xmlns:h="http://java.sun.com/jsf/html"
    xmlns:f="http://java.sun.com/jsf/core">

<head>
<meta http-equiv="Content-Type" content="text/html;
charset=UTF-8" />
<title>Primeiro Exemplo</title>
</head>
<body>
    <h:outputText value="Olá Mundo!" />
</body>
</html>
```

3) Para testar a aplicação, acesse o endereço:

[http://localhost:8080/ModuloWeb/welcome.xhtml](http://localhost:8080/ModuloWeb/welcome.xhtml)

