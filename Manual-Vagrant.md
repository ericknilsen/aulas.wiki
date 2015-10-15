1) Faça o download do box

2) Abra o console, navegue até o diretório do box e digite:

_$ vagrant box add --name ambiente_aula aula.box_  //ver se é necessário

_$ vagrant init aula.box_

_$ vagrant up_

2) Abra o arquivo Vagrantfile e acrescente as linhas que faltam :

```
config.vm.box = "aula.box"
config.vm.provision :shell, path: "share.sh"  
config.vm.network :forwarded_port, guest: 80, host: 4567 	 	
config.vm.network :forwarded_port, guest: 5432, host: 5433
```