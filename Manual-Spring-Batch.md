## Manual: criando Jobs com Spring Batch

O objetivo deste manual é descrever os passos para a criação de Jobs com Spring Batch. As ferramentas utilizadas serão:

* VSCode
* JDK
* Maven
* Spring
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
2) Dentro do diretório, crie o script _configure.sh_ com o seguinte conteúdo 

```shell
# Instalação e configuração do JDK
sudo apt-get install -y python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install -y oracle-java8-installer

# Instalação e configuração do PostgreSQL
sudo apt-get install -q -y postgresql pgadmin3
sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'postgres';"
POSTGRESQL_DIR="$(find /etc/postgresql -type d | grep main)"
POSTGRESQL_CONF=$POSTGRESQL_DIR"/postgresql.conf"
sudo chmod 777 $POSTGRESQL_CONF
sudo sed -i "59s/.*/listen_addresses = '*'/" $POSTGRESQL_CONF
PG_HBA_CONF=$POSTGRESQL_DIR"/pg_hba.conf"
sudo chmod 777 $PG_HBA_CONF
sudo sed -i "85s/.*/local all postgres trust/" $PG_HBA_CONF
sudo echo "host all all all password" >> $PG_HBA_CONF
sudo /etc/init.d/postgresql restart

# Instalação do editor VSCode
wget -O VSCode.tar.gz https://go.microsoft.com/fwlink/?LinkID=620884; 
tar -xvzf VSCode.tar.gz; 
rm VSCode.tar.gz;
sudo ln -s $(pwd)/VSCode-linux-x64/code /usr/local/bin/code;
sudo apt-get install libgconf-2-4

cd ..
sudo chmod -R 777 Tools
```

3) Execute o script

```shell
$ sudo sh configure.sh | tee -a logfile
```

### Criando a primeira aplicação

1) Cria a seguinte estrutura de diretório:
```
└── src
    └── main
        └── java
            └── hello
```
```shell
mkdir -p src/main/java/hello
```


### Referências

* https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/htmlsingle/