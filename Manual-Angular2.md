## Manual: criando uma aplicação com Angular2

1) No terminal, execute os comandos:

```script
mkdir exemplo-angular2
cd exemplo-angular2
``` 

2) Inicialize o npm:

```script
npm init -y
``` 

2) Abra o _Sublime Text_ e importe o diretório criado

3) Crie o arquivo _main.js_ na pasta _ExemploAngularJS/js_ e insira o código abaixo para instanciar um módulo:

```javascript
var app = angular.module('Hello', []);
```

4) Crie o arquivo _HelloController.js_ na pasta _ExemploAngularJS/js_ e insira o código abaixo para a criação de um controlador e atualização do modelo a partir de uma função:

```javascript
app.controller('HelloController', function($scope) {
    $scope.total = 0;

    $scope.incrementar = function() {
        $scope.total++;
    }
});
```

5) Crie o arquivo _index.html_ na pasta _ExemploAngularJS_ com o seguinte conteúdo:

```html
<!doctype html>
<html lang="pt" ng-app="Hello">
<head>
    <meta charset="UTF-8">
    <title>Hello World</title>        
</head>
<body ng-controller="HelloController">
    <button ng-click="incrementar()">Clicar</button>
    <label>Você clicou: {{total}} vezes</label>
    
    <script src= "http://ajax.googleapis.com/ajax/libs/angularjs/1.3.14/angular.min.js">
    </script> 
    <script src="js/main.js"></script>
    <script src="js/HelloController.js"></script>    
</body>
</html>
```