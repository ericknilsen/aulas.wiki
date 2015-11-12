1) Faça o [download](https://drive.google.com/folderview?id=0B8K4IyiBSlnNZTNjbzRIdXJ2X1k&usp=sharing) do box e do script de inicialização

2) Abra o console, navegue em um diretório da sua escolha e digite:

_$ vagrant init ubuntu/trusty64_

3) Abra o arquivo Vagrantfile gerado e acrescente a linha:

```
config.vm.network :forwarded_port, guest: 5432, host: 5433
```

4) Crie o arquivo configure.sh com o seguinte conteúdo:

```
#!/usr/bin/env bash

cd /vagrant

echo "Selecione o SO hospedeiro:  1-Linux / 2-Windows"

n=0
while [ $n != 1 ] && [ $n != 2 ] 
do
	read n
	case $n in
	    1) wget -O eclipse.tar.gz http://eclipse.c3sl.ufpr.br/technology/epp/downloads/release/luna/SR2/eclipse-jee-luna-SR2-linux-gtk-x86_64.tar.gz; 
	       tar -xvzf eclipse.tar.gz; 
 	       rm eclipse.tar.gz;;
	    2) wget -O eclipse.zip http://eclipse.c3sl.ufpr.br/technology/epp/downloads/release/luna/SR2/eclipse-jee-luna-SR2-win32-x86_64.zip; 
	       sudo apt-get install -y unzip; 
	       unzip eclipse.zip;
	       rm eclipse.zip;;
	    *) echo "Opção inválida";;
	esac
done

wget -O jboss-as-7.1.1.Final.tar.gz http://download.jboss.org/jbossas/7.1/jboss-as-7.1.1.Final/jboss-as-7.1.1.Final.tar.gz

tar -xvzf jboss-as-7.1.1.Final.tar.gz

rm jboss-as-7.1.1.Final.tar.gz

sudo apt-get update

sudo apt-get install -q -y postgresql

sudo -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'postgres';"

POSTGRESQL_CONF="/etc/postgresql/9.3/main/postgresql.conf"

sudo sed -i "59s/.*/listen_addresses = '*'/" $POSTGRESQL_CONF

PG_HBA_CONF="/etc/postgresql/9.3/main/pg_hba.conf"

sudo echo "host all all all password" >> $PG_HBA_CONF

sudo mkdir /usr/local/java/

wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/7u79-b15/jdk-7u79-linux-x64.tar.gz" -O jdk-7u79-linux-x64.tar.gz

sudo tar xvzf jdk-7u79-linux-x64.tar.gz 

sudo rm jdk-7u79-linux-x64.tar.gz

sudo apt-get install -y default-jre

/vagrant/jboss-as-7.1.1.Final/bin/add-user.sh 'admin' 'treinamento'
/vagrant/jboss-as-7.1.1.Final/bin/add-user.sh -a 'user' 'treinamento'

5) No console, dentro do diretório do box, digite:

_$ vagrant up_
```

6) Após o carregamento da box, acesse-a via ssh:

_$ vagrant ssh_

7) Execute o script para configuração da máquina:

_$ sh /vagrant/configure.sh_

8) Instale o PgAdmin3 no SO do hospedeiro:

$ sudo apt-get install pgadmin3

9) Teste a conexão com o banco de dados:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant01.png)

10) Abra o eclipse e escolha um workspace

11) Adicione um novo servidor

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant02.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant03.png)

12) Indique os diretórios do JBoss e do JDK:

12.1) Adicione um novo JDK

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant04.png)

12.2) Selecione o tipo _Standard VM_

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant05.png)

12.2) Selecione o tipo _Standard VM_

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant06.png)

12.3) Indique o diretório do JDK contido em _\<diretório do box\>/ambiente_

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant07.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant08.png)

13) Teste o servidor: [http://localhost:8080](http://localhost:8080)