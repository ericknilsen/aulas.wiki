## Manual: criando o ambiente de desenvolvimento

O objetivo deste manual é descrever os passos para a criação do ambiente de desenvolvimento que será utilizado nas disciplinas ministradas pelo professor [Erick Souza](http://lattes.cnpq.br/8320305785824832). O ambiente será criado no Linux (Ubuntu), utilizando as seguintes ferramentas:

* Eclipse
* JDK
* JBoss
* PostgreSQL

### Criando uma máquina virtual
1) Instale o Oracle Virtual Box

2) Faça o download do [Lubuntu](http://lubuntu.br.uptodown.com/ubuntu)

3) No terminal, execute os seguintes comandos:

```shell
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install gcc
sudo apt-get install make
```

### Fazendo o download dos arquivos

1) Faça o download do [Eclipse IDE for Java EE Developers](https://eclipse.org/downloads/) e descompacte o arquivo. Neste manual foi utilizado o Eclipse Luna SR2 (4.4.2) 64 bits.

2) Faça o download do [JBoss](http://www.jboss.org/jbossas/downloads/). Neste manual foi utilizada a versão 7.1.


### Instalando o JDK

1) Adicione o repositório do Web Upd8:

_$ sudo add-apt-repository ppa:webupd8team/java_

2) Atualize a lista de pacotes disponíveis:

_$ sudo apt-get update_

3) Finalmente, instale o pacote do JDK 7:

_$ sudo apt-get install oracle-java7-installer_

4) Para verificar se a instalação funcionou, verifique a versão do JDK com o seguinte comando:

_$ java -version_

5) Você também pode verificar a versão do compilador:

_$ javac -version_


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

10) Selecione a pasta descompactada do JBoss que você baixou e a versão do JRE instalado.

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente04.png)

11) Inicie o servidor e verifique se ele está funcionando corretamente, acessando o endereço [http://localhost:8080/](http://localhost:8080/). 

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente05.png)

12) Clique em Administration Console e siga os passos solicitados para adicionar um usuário.

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente06.png)

13) Abra o terminal e navegue para a pasta bin do JBoss. 

_$ cd tools/jboss-eap-6.4/bin_

14) Execute o shell-script add-user.sh

_$ ./add-user.sh_ 

15) Escolha o tipo a) Management User

16) Digite login e senha:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente07.png)

_Username: admin_

_Password: treinamento_

_Re-enter Password : treinamento_

17) [Enter] -> yes -> yes

18) Acesse novamente o endereço  o endereço [http://localhost:8080/](http://localhost:8080/) e clique em Administration Console

19) Digite o login e a senha cadastrados

20) Execute o shell-script add-user.sh

_$ ./add-user.sh_ 

20) Escolha o tipo b) Application User

21) Digite os valores conforme solicitado:

_Enter the details of the new user to add._

_Realm (ApplicationRealm) : ApplicationRealm_

_Username: user_

_Password: treinamento_

_Re-enter Password : treinamento_

_What roles do you want this user to belong to? (Please enter a comma separated list, or leave blank for none): app_


### Instalando o PostgreSQL e PgAdmin3

1) Execute o comando para instalar o SGBD e o cliente

_$ sudo apt-get install postgresql pgadmin3_ 

2) Altere a senha do usuário padrão postgres

_$ sudo -u postgres psql_ 

_ALTER USER postgres WITH PASSWORD 'treinamento';_

_\q_ 

3) Execute o PgAdmin3

_$ pgadmin3_    

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente08.png)