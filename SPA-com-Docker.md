## Manual: criando uma aplicação completa

O objetivo deste manual é descrever os passos para a criação de uma aplicação SPA completa utilizando Docker. A aplicação será construída conforme arquitetura da figura abaixo:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app01.png)

### Configurações 

1) Instale o [Docker](https://docs.docker.com/install)

2) [Baixe o repositório](https://github.com/ericknilsen/HandsOn/tree/master/docker/ambiente) com os arquivos de configuração do Docker

3) Configure os containers

- Navegue para dentro do diretório _ambiente_
- Dentro do arquivo _docker-compose.yml_, atualize o caminho do WildFly: 
**/home/erick/Tools/wildfly-10.1.0.Final**/standalone/deployments:
/opt/jboss/wildfly/standalone/deployments/
- Inicialize os containers:
```shell
$ sudo docker-compose up
```
- Configure o datasource
```shell
$ wget https://jdbc.postgresql.org/download/postgresql-9.1-903.jdbc4.jar
$ mv postgresql-9.1-903.jdbc4.jar /home/erick/Tools/wildfly-10.1.0.Final/standalone/deployments/postgresql.jar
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

Execute o [manual para criação de uma Aplicação SPA completa](https://github.com/ericknilsen/Aulas/wiki/Manual-Aplica%C3%A7%C3%A3o-SPA-Completa)
