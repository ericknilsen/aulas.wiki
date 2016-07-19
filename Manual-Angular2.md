## Manual: criando uma aplicação com Angular2

1) No terminal, execute os comandos para criar e navegar para dentro de um diretório:

```script
mkdir exemplo-angular2
cd exemplo-angular2
``` 

2) Inicialize o npm dentro do diretório criado:

```script
npm init -y
``` 

O comando acima criará um arquivo chamado _package.json_ no diretório raiz da aplicação, que conterá as informações do projeto.

Edite o arquivo _package.json_ e adicione o seguinte conteúdo nele:

```javascript
{
   "name": "exemplo-angular2",
  "version": "1.0.0",
  "scripts": {
    "tsc": "tsc",
    "tsc:w": "tsc -w",
    "lite": "lite-server",
    "start": "concurrent \"npm run tsc:w\" \"npm run lite\" "
  },
  "license": "ISC",
  "dependencies": {
    "angular2": "2.0.0-beta.0",
    "systemjs": "0.19.6",
    "es6-promise": "3.0.2",
    "es6-shim": "0.33.3",
    "reflect-metadata": "0.1.2",
    "rxjs": "5.0.0-beta.0",
    "zone.js": "0.5.10"
  },
  "devDependencies": {
    "concurrently": "1.0.0",
    "lite-server": "1.3.1",
    "typescript": "1.7.3"
  }
}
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