## Manual: criando o ambiente de desenvolvimento

O objetivo deste manual é descrever os passos para a criação do ambiente de desenvolvimento que será utilizado nas disciplinas ministradas pelo professor [Erick Souza](http://lattes.cnpq.br/8320305785824832). O ambiente será criado no Linux (Lubuntu), utilizando as seguintes ferramentas:

* Eclipse
* JDK
* JBoss
* PostgreSQL

### Criando uma máquina virtual

1) Instale o [Oracle VirtualBox](http://www.oracle.com/technetwork/pt/server-storage/virtualbox/downloads/index.html)

2) Faça o download do [Lubuntu](http://lubuntu.br.uptodown.com/ubuntu)

3) Crie uma nova máquina virtual e siga os passos para instalação do Lubuntu

4) No terminal, execute os seguintes comandos:

```shell
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install gcc
$ sudo apt-get install make
```

5) Na máquina virtual, acesse o menu Dispositivos -> Inserir imagem do CD dos adicionais para convidado...
 
6) No terminal, navegue até o diretório montado e digite

```shell
$ sudo ./VBoxLinuxAdditions.run
```

7) Reinicie a VM

### Configurando o ambiente de desenvolvimento

1) Crie um diretório e navegue para dentro dele 

```shell
$ mkdir Tools
$ cd Tools
```
2) Dentro do diretorio, crie o script configure.sh com o seguinte conteúdo 

```shell

```

3) Execute o script

```shell
$ sudo sh configure.sh 
```

### Instalando o JBoss

1) Abra o eclipse, clique na aba Help e, em seguida, em Eclipse Marketplace.

2) Pesquise pelo termo “jboss”.

3) Identifique a versão do JBoss tools para o eclipse utilizado e clique em install.

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente01.png)

4) Deixe todas as opções marcadas.

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente02.png)

5) Aceite os termos e clique em Finish.

6) Reinicie o eclipse conforme solicitado.

7) Na aba Servers, clique com o botão direito e, em seguida, em New -> Server.

8) Marque a opção JBoss AS 7.1

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente03.png)

9) Next -> Next

10) Selecione a pasta descompactada do JBoss e a versão do JRE instalado.

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente04.png)

11) Inicie o servidor e verifique se ele está funcionando corretamente, acessando o endereço [http://localhost:8080/](http://localhost:8080/). 

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente05.png)

