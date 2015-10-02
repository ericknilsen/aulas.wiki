## Manual: criando uma aplicação completa

O objetivo deste manual é descrever os passos para a criação de uma aplicação completa que será utilizada nas disciplinas ministradas pelo professor [Erick Souza](http://lattes.cnpq.br/8320305785824832). A aplicação será construída conforme arquitetura da figura abaixo:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app01.png)

### Configurações Iniciais

1) Execute o [manual para a criação do ambiente de desenvolvimento](https://github.com/ericknilsen/aulas/wiki/Manual-Ambiente)

2) Execute o [manual para criação de um EJB](https://github.com/ericknilsen/aulas/wiki/Manual-EJB)

3) Execute o [manual para a realização de persistência com JPA](https://github.com/ericknilsen/aulas/wiki/Manual-JPA)

4) Execute o [manual para a criação de um serviço REST](https://github.com/ericknilsen/aulas/wiki/Manual-REST) 

4.1) Associe o projeto Rest ao EAR criado no passo 2

4.2) Transfira a interface remota br.unifor.bean.MeuBeanRemote do cliente EJB para o módulo EJB

4.3) Transfira a entidade br.unifor.entity.Empregado do cliente EJB para o módulo EJB

4.4) Remova o cliente EJB, pois este não será mais necessário

4.5) Adicione o módulo EJB ao Build Path do projeto Rest

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app02.png)


### Integrando Rest+EJB+JPA

1) No projeto Rest:

1.1) Crie a classe EmpregadoResource e implemente o código abaixo:

```java
package br.unifor.restful.resources;

import javax.ejb.EJB;
import javax.ws.rs.GET;
import javax.ws.rs.POST;
import javax.ws.rs.Path;
import javax.ws.rs.PathParam;
import javax.ws.rs.Produces;

import br.unifor.bean.service.MeuBeanRemote;
import br.unifor.entity.Empregado;
import br.unifor.restful.model.EmpregadoVO;

@Path("/empregado")
public class EmpregadoResource {
    
    @EJB(name="MeuBean")
    private MeuBeanRemote meuBean;
    
    @Path("{id}")
    @GET
    @Produces("application/json")
    public EmpregadoVO getEmpregado(@PathParam("id") Long id) {
        Empregado emp = meuBean.buscarEmpregado(id);
    
        EmpregadoVO empregadoVO = new EmpregadoVO();
        empregadoVO.setId(emp.getId());
        empregadoVO.setNome(emp.getNome());

        return empregadoVO;
    }
}
```

1.2) Crie a classe EmpregadoVO utilizando a anotação @XmlRootElement para representar objetos JSON

```java
package br.unifor.restful.model;

import javax.xml.bind.annotation.XmlRootElement;

@XmlRootElement
public class EmpregadoVO {
    
    private Long id;
    
    private String nome;

    //gets and sets
}
```

1.3) Insira um provider para realizar a injeção de dependência via @EJB

```java
package br.unifor.restful.util;

import com.sun.jersey.core.spi.component.ComponentContext;
import com.sun.jersey.core.spi.component.ComponentScope;
import com.sun.jersey.spi.inject.Injectable;
import com.sun.jersey.spi.inject.InjectableProvider;

import javax.ejb.EJB;
import javax.naming.Context;
import javax.naming.InitialContext;
import javax.ws.rs.ext.Provider;

import java.lang.reflect.Type;

/**
 * JAX-RS EJB Injection provider.
 */
@Provider
public class EJBProvider implements InjectableProvider<EJB, Type> {

    public ComponentScope getScope() {
             return ComponentScope.Singleton;
    }

    public Injectable<Object> getInjectable(ComponentContext cc, EJB ejb, Type t) {
             if (!(t instanceof Class)) return null;

             try {            
                 Context ic = new InitialContext();
                      
                 final Object o = ic.lookup("java:global/ProjetoEAR/ModuloEJB/"+ejb.name());

                 return new Injectable<Object>() {
                       public Object getValue() {
                           return o;
                       }
                 };
             } catch (Exception e) {
                e.printStackTrace();
                return null;
            }
     }
}
```

2) No módulo EJB:

2.1) Implemente o método buscarEmpregado no MeuBean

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
    $http.get('http://localhost:8080/ExemploRest/rest/empregado/'+
       $scope.id).success(            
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


### Adicionando layout ao cliente com Bootstrap

1) Faça o download do Bootstrap

2) Copie os arquivos baixados para a pasta WebContent do projeto Rest

3) Altere o código do arquivo empregado.html para

```html
<!doctype html>
<html lang="pt" ng-app="EmpregadoApp">
 <head>
    <meta charset="UTF-8">
    <title>Empregado</title>    
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/css/bootstrap.min.css">    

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
   <input type="text" ng-model="id" class="form-control">           
   </div>          
   <button class="btn btn-primary" ng-click="buscarEmpregado()">
       Buscar</button>  
   </fieldset>        
       </div>          
       <div class="col-md-1">
          <div class="form-group">
          <label>Nome</label>        
       {{empregado.nome}}
       </div>
   </div>
 </form>
    
 <script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.3.14/angular.min.js"></script>
 <script src="js/main.js"></script>
 <script src="js/EmpregadoController.js"></script>    
    </body>
</html>
```

4) Abra o arquivo empregado.html em um navegador e teste o seu funcionamento