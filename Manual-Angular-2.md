## Manual: criando uma aplicação com Angular 2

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

3) Edite o arquivo _package.json_ e adicione o seguinte conteúdo nele:

```javascript
{
  "name": "exemplo-angular2",
  "version": "1.0.0",
  "scripts": {
    "tsc": "tsc",
    "clean": "rm -r app/js/*",
    "tsc:w": "tsc -w",
    "lite": "lite-server",
    "start": "concurrent \"npm run tsc:w\" \"npm run lite\" "
  },
  "author": "Erick Souza",
  "license": "ISC",
  "dependencies": {
    "angular2": "2.0.0-beta.0",
    "bootstrap": "3.3.6",
    "es6-promise": "3.0.2",
    "es6-shim": "0.34.1",
    "jquery": "2.2.0",
    "reflect-metadata": "0.1.3",
    "rxjs": "5.0.0-beta.0",
    "systemjs": "0.19.6",
    "zone.js": "0.5.10"
  },
  "devDependencies": {
    "concurrently": "1.0.0",
    "lite-server": "1.3.1",
    "typescript": "1.7.5"
  }
}
``` 

Em ‘scripts’ temos os comandos que executaremos para compilar e inicializar nosso servidor local, e em ‘dependencies’ e ‘devDependencies’ temos informações das bibliotecas a serem incluídas e utilizadas no projeto.

Perceba que o comando _start_ cria uma concorrência entre os comandos _npm run tsc:w_ e _npm run lite_. Em particular, o parâmetro w (_watch mode_) habilita o modo de escuta do compilador, isto é, alterações nos arquivos do projeto serão automaticamente percebidas pelo servidor de aplicação.

4) Baixe as bibliotecas:

```script
npm install
```

Este comando irá instalar as dependências definidas no passo anterior, tais como _angular2_ e _bootstrap_

5) Crie o arquivo de configuração do TypeScript e acrescende o seguinte conteúdo:

```script
touch tsconfig.json
```

```javascript
{
  "compilerOptions": {
    "target": "ES5",
    "module": "system",
    "moduleResolution": "node",
    "sourceMap": true,
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "removeComments": false,
    "noImplicitAny": false,
    "outDir": "app/js"
  },
  "exclude": [
    "node_modules"
  ]
}
```

O arquivo acima define as configurações do projeto, como por exemplo _"outDir": "app/js"_ que inclui todos os arquivos .js (JavaScript) e .map (mapeamento) gerados pela compilação do TypeScript dentro do diretório _app/js_. Do ponto de vista da organização do código, é útil separar tais arquivos dos arquivos .ts (TypeScript), pois apenas os arquivos .ts devem ser alterados. 

6) Monte um componente conforme os passos a seguir:

6.1) Crie o diretório 'app' dentro de 'exemplo-angular2'

```script
mkdir app
cd app
```

6.2) Crie o arquivo _app/app-component.ts_ e acrescende o seguinte conteúdo:
 
```script
touch app-component.ts
```

```typescript
import {Component} from 'angular2/core';
 
@Component({
    selector: 'meu-app',
    template: '<h1>Meu primeiro app com o Angular 2!!!</h1>'
})
export class AppComponent{}
```

Um componente é uma classe TypeScript que utiliza a anotação @Component contendo uma quantidade variável de atributos. Neste exemplo, temos dois:
- selector: contém o nome da tag que pode ser referenciada dentro de uma página html para carregar a view associada ao component.
- template: contém o conteúdo da view associada ao component.

Em particular, este componente não possui um comportamento associado, já que a classe está vazia.

7) Crie o arquivo de inicialização _app/boot.ts_ e acrescende o seguinte conteúdo:

```script
touch boot.ts
```

```typescript
import {bootstrap}    from 'angular2/platform/browser'
import {AppComponent} from './app-component'
 
bootstrap(AppComponent);
```

Este arquivo irá inicializar a aplicação e possíveis dependências que sejam necessárias utilizando o método _bootstrap()_ (que não tem nada a ver com o framework Bootstrap para criação de layouts responsivos).

8) Crie o arquivo _index.html_ na raiz da aplicação e acrescende o seguinte conteúdo:

```script
cd ..
touch index.html
```

```html
<html>
 
  <head>
    <title>Angular 2 - Primeira Aplicação</title>
 
    <!-- 1. Carregam as bibliotecas da aplicação -->
    <script src="node_modules/angular2/bundles/angular2-polyfills.js"></script>
    <script src="node_modules/systemjs/dist/system.src.js"></script>
    <script src="node_modules/rxjs/bundles/Rx.js"></script>
    <script src="node_modules/angular2/bundles/angular2.dev.js"></script>
 
    <!-- 2. Configura o SystemJS, que é responsável por carregar os arquivos js assincronamente -->
    <script>
      System.config({
        packages: {        
          app: {
            format: 'register',
            defaultExtension: 'js'
          }
        }
      });
      System.import('app/js/boot').then(null, console.error.bind(console));
    </script>
 
  </head>
 
  <!-- 3. Exibe a aplicação -->
  <body>
    <meu-app>Carregando...</meu-app>
  </body>
  
</html>
```

Esta página será a primeira carregada na aplicação e possui três partes importantes:
- Carregamento das bibliotecas necessárias à aplicação, como as do Algular2 e Bootstrap (que ainda não adicionamos).
- Configuração do SistemJS, responsável pelo carregamento assíncrono dos arquivos. Repare que o arquivo boot.ts criado no passo anterior é carregado.
- Exibição da aplicação, que utiliza a tag _\<meu-app\>_ definida no atributo selector do AppComponent.

9) Compile e execute a aplicação:

```script
npm run tsc
npm start
```

O primeiro comando compila a aplicação, gerando os arquivos .js e .map, e o segundo a executa.

10) Modifique o arquivo _app-component.ts_:

```typescript
import {Component} from 'angular2/core';

@Component({
    selector: 'meu-app',
    templateUrl: 'app/view/pagina.html'
})
export class AppComponent{

    total:number = 0;

    incrementar():number {
        return this.total++;
    }
}
```

O código acima apresenta duas modificações:
- A primeira substitui o atributo _template_ por _templateUrl_, permitindo que a view seja inserida em um arquivo distinto do componente.
- A segunda implementa o comportamento no componente através do método _incrementar()_, que modifica o valor do atributo _total_.

11) Crie o arquivo _app/view/pagina.html_ com o seguinte conteúdo:

```html
<!doctype html>
<html lang="pt">
    <head>
           <title>Página</title> 
    </head>
    <body>
        <button (click)="incrementar()">Clicar</button>
        <label>Você clicou: {{total}} vezes</label>        
    </body>
</html>
```

A nova página adiciona um evento ao botão utilizando o elemento _(click)_, que captura o clique e chama o método _incrementar()_ do component. 


### Referências

- [DevDocs / Angular 2.0 TypeScript](http://devdocs.io/angular~2.0_typescript/)
- [Kazale IT - Curso Básico de Angular 2](http://kazale.com/curso-basico-angular-2/)
- [Angular DOCS](https://angular.io/docs/ts/latest/)