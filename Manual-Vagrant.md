1) Faça o [download](https://drive.google.com/folderview?id=0B8K4IyiBSlnNZTNjbzRIdXJ2X1k&usp=sharing) do box e do script de inicialização

2) Abra o console, navegue até o diretório do box e digite:

_$ vagrant init javaee_env.box_

3) Abra o arquivo Vagrantfile e acrescente as linhas que faltam:

```
config.vm.box = "javaee_env.box"

config.vm.provision :shell, path: "share.sh"  

config.vm.network :forwarded_port, guest: 80, host: 4567 	 	
config.vm.network :forwarded_port, guest: 5432, host: 5433
```

4) No console, dentro do diretório do box, digite:

_$ vagrant up_

5) As ferramentas do ambiente de desenvolvimento estarão dentro de _\<diretório do box\>/ambiente_

6) Instale o PgAdmin3:

$ sudo apt-get install pgadmin3

7) Teste a conexão com o banco de dados:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant01.png)

8) Abra o eclipse e escolha um workspace

9) Adicione um novo servidor

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant02.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant03.png)

10) Indique os diretórios do JBoss e do JDK:

10.1) Adicione um novo JDK

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant04.png)

10.2) Selecione o tipo _Standard VM_

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant05.png)

10.2) Selecione o tipo _Standard VM_

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant06.png)

10.3) Indique o diretório do JDK contido em _\<diretório do box\>/ambiente_

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant07.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/vagrant/vagrant08.png)

11) Teste o servidor: [http://localhost:8080](http://localhost:8080)