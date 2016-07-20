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
    "angular2": "2.0.0-beta.1",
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
    "lite-server": "1.3.2",
    "typescript": "1.7.5"
  }
}
``` 

Em ‘scripts’ temos os comandos que executaremos para compilar e inicializar nosso servidor local, e em ‘dependencies’ e ‘devDependencies’ temos informações das bibliotecas a serem incluídas e utilizadas no projeto.

4) Baixe as bibliotecas:

```script
npm install
```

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

7) Crie o arquivo de inicialização _app/boot.ts_ e acrescende o seguinte conteúdo:

```script
touch boot.ts
```

```typescript
import {bootstrap}    from 'angular2/platform/browser'
import {AppComponent} from './app-component'
 
bootstrap(AppComponent);
```

8) Crie o arquivo _index.html_ na raiz da aplicação e acrescende o seguinte conteúdo:

```script
cd ..
touch index.html
```

```html
<html>
 
  <head>
    <title>Angular 2 QuickStart</title>
 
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
      System.import('app/boot').then(null, console.error.bind(console));
    </script>
 
  </head>
 
  <!-- 3. Exibe a aplicação -->
  <body>
    <meu-app>Carregando...</meu-app>
  </body>
  
</html>
```

9) Compile e execute a aplicação:
```script
npm run tsc
npm start
```

10) Modifique o arquitvo _app-component.ts_:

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

11) Crie o arquivo _app/view/pagina.html_ com o seguinte conteúdo:

```typescript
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