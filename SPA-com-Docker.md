## Manual: criando uma aplicação completa

O objetivo deste manual é descrever os passos para a criação de uma aplicação SPA completa utilizando Docker. A aplicação será construída conforme arquitetura da figura abaixo:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app01.png)

### Configurações 

1) Instale o [Docker](https://docs.docker.com/install)

2) [Baixe o repositório](em breve) com os arquivos de configuração do Docker

3) Configure os containers

- Navegue para dentro do diretório _ambiente_
- Inicialize os containers:
```shell
$ sudo docker-compose up
```
- Configure o datasource
```shell
$ sudo docker-compose exec app /opt/jboss/wildfly/bin/jboss-cli.sh --connect controller=127.0.0.1
$ module add --name=org.postgres --resources=/opt/jboss/wildfly/standalone/deployments/postgresql.jar --dependencies=javax.api,javax.transaction.api
$ /subsystem=datasources/jdbc-driver=postgres:add(driver-name="postgres",driver-module-name="org.postgres",driver-class-name=org.postgresql.Driver)
$ data-source add --jndi-name=java:/TreinamentoDS --name=PostgresPool --connection-url=jdbc:postgresql://db:5432/banco --driver-name=postgres --user-name=postgres --password=treinamento
```
4) Acesse o endereço [http://localhost:8080](http://localhost:8080)

5) Entre no console de administração do JBoss e verifique a conectividade do Datasource criado

6) Execute o [manual para a criação do ambiente de desenvolvimento](https://github.com/ericknilsen/aulas/wiki/Manual-Ambiente)

7) Use o PgAdmin para se conectar ao banco de dados do container
- Descubra o ip do container que hospeda o banco de dados:
```
$ sudo docker network ls
# Exemplo de saída
b946fa167bbd        ambiente_backend             bridge              local
cedbcab910a5        ambiente_banco               bridge              local

$ sudo docker network inspect cedbcab910a5

# Selecione o endereço IPV4
...
 "IPv4Address": "172.20.0.2/16",
...
```
8) Utilize o endereço IP de saída como valor do host nos dados da conexão

### Construção da aplicação

2) Execute o [manual para criação de um EJB](https://github.com/ericknilsen/aulas/wiki/Manual-EJB)

3) Execute o [manual para a realização de persistência com JPA](https://github.com/ericknilsen/aulas/wiki/Manual-JPA)

4) Execute o [manual para a criação de um serviço REST](https://github.com/ericknilsen/aulas/wiki/Manual-REST) 

4.1) Associe o projeto Rest ao EAR criado no passo 2

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app02.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app03.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app04.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app05.png)

4.2) Transfira a interface remota br.unifor.bean.MeuBeanRemote do cliente EJB para o módulo EJB

4.3) Transfira a entidade br.unifor.entity.Empregado do cliente EJB para o módulo EJB

4.4) Remova o cliente EJB, pois este não será mais necessário

4.5) Adicione o módulo EJB ao Build Path do projeto Rest

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app06.png)

### Integrando Rest+EJB+JPA

1) No projeto Rest:

1.1) Crie a classe EmpregadoResource e implemente o código abaixo:

```java
package br.unifor.restful.resources;

import javax.ejb.EJB;
import javax.ejb.Stateless;
import javax.ws.rs.GET;
import javax.ws.rs.Path;
import javax.ws.rs.PathParam;
import javax.ws.rs.Produces;

import br.unifor.bean.MeuBeanRemote;
import br.unifor.entity.Empregado;

@Stateless
@Path("/empregado")
public class EmpregadoResource {

    @EJB
    private MeuBeanRemote meuBean;
   
    @Path("{id}")
    @GET
    @Produces("application/json")
    public Empregado buscar(@PathParam("id") Long id) {
        Empregado emp = meuBean.buscarEmpregado(id);

        Empregado empregado = new Empregado();
        empregado.setId(emp.getId());
        empregado.setNome(emp.getNome());

        return empregado;
    }
}
```

2) No módulo EJB:

2.1) Implemente o método buscarEmpregado em _MeuBean_

```java
@Override
public Empregado buscarEmpregado(Long id) {                    
    return empregadoDAO.buscar(id);
}
```

2.2) Implemente o método buscar no EmpregadoDAO

```java
public Empregado buscar(Long id) {
    return manager.find(Empregado.class, id);        
}
```

3) Teste o serviço acessando o endereço:

[http://localhost:8080/ExemploRest/rest/empregado/1](http://localhost:8080/ExemploRest/rest/empregado/1)

O resultado deve ser um objeto JSON que representa os dados do empregado com id=1

_{"id":"1","nome":"Pedro"}_


### Criando um cliente com AngularJS para consumir o serviço

1) Execute o [manual para a criação de uma aplicação AngularJS](https://github.com/ericknilsen/aulas/wiki/Manual-AngularJS), criando os arquivos dentro da pasta WebContent do projeto Rest

2) Crie o arquivo main.js na pasta js e insira o código abaixo para instanciar um módulo

```javascript
var app = angular.module('EmpregadoApp', []);
```

3) Crie o arquivo EmpregadoController.js na pasta js e insira o código abaixo para a criar um controlador e atualizar o modelo a partir de uma função

```javascript
app.controller('EmpregadoController', function($scope, $http) {    
$scope.empregado = {};    
$scope.buscarEmpregado = function() {                
    $http.get('http://localhost:8080/ExemploRest/rest/empregado/'+$scope.id).success(
            function(dados) {                                       
                 $scope.empregado = dados;                
            }
        ).error(function(data,status,headers,config) {            
            console.log("Erro ao buscar recurso");        
        });
};    
});
```

4) Crie o arquivo empregado.html na pasta WebContent com o seguinte conteúdo

```html
<!doctype html>
<html lang="pt" ng-app="EmpregadoApp">
<head>
    <meta charset="UTF-8">
    <title>Empregado</title>        
</head>
<body ng-controller="EmpregadoController">
    <form class="form-inline" name="formEmpregado">
        ID Empregado: <input type="text" ng-model="id">
        <button ng-click="buscarEmpregado()">Buscar</button>
    </form>
    <table>
        <thead>
            <tr>
                <th>Id</th>
                <th>Nome</th>                                
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>{{empregado.id}}</td>
                <td>{{empregado.nome}}</td>
            </tr>
        </tbody>
    </table>
    
    <script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.3.14/angular.min.js"></script>
    <script src="js/main.js"></script>
    <script src="js/EmpregadoController.js"></script>    
</body>
</html>
```

5) Abra o arquivo empregado.html em um navegador e teste o seu funcionamento

[http://localhost:8080/ExemploRest/empregado.html](http://localhost:8080/ExemploRest/empregado.html)

### Adicionando layout ao cliente com Bootstrap

1) Altere o código do arquivo empregado.html para

```html
<!doctype html>
<html lang="pt" ng-app="EmpregadoApp">
<head>
<meta charset="UTF-8">
<title>Empregado</title>
<link rel="stylesheet"
	href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">

</head>
<body ng-controller="EmpregadoController">
	<div class="jumbotron">
		<div class="container">
			<h3>Tela de empregado</h3>
		</div>
	</div>

	<form name="formEmpregado">
		<div class="col-md-1">
			<fieldset>
				<div class="form-group">
					<label>ID</label>
				</div>
				<div class="form-group">
					<input type="text" ng-model="id" class="form-control">
				</div>
				<button class="btn btn-primary" ng-click="buscarEmpregado()">Buscar</button>
			</fieldset>
		</div>
		<div class="col-md-1">
			<fieldset>
				<div class="form-group">
					<label>Nome</label>
				</div>
				<div class="form-group">{{empregado.nome}}</div>
			</fieldset>
		</div>
	</form>

	<script
		src="http://ajax.googleapis.com/ajax/libs/angularjs/1.3.14/angular.min.js"></script>
	<script src="js/main.js"></script>
	<script src="js/EmpregadoController.js"></script>
</body>
</html>
```

2) Abra o arquivo empregado.html em um navegador e teste o seu funcionamento

[http://localhost:8080/ExemploRest/empregado.html](http://localhost:8080/ExemploRest/empregado.html)