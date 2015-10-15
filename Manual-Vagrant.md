1) Faça o [download](https://drive.google.com/file/d/0B8K4IyiBSlnNRHBVVXdlcXpDU0k/view?usp=sharing) do arquivo que contém o box

2) Abra o console, navegue até o diretório do box e digite:

_$ vagrant init aula.box_

_$ vagrant up_

3) Abra o arquivo Vagrantfile e acrescente as linhas que faltam:

```
config.vm.box = "aula.box"

config.vm.provision :shell, path: "share.sh"  

config.vm.network :forwarded_port, guest: 80, host: 4567 	 	
config.vm.network :forwarded_port, guest: 5432, host: 5433
```

4) No console, dentro do diretório do box, digite:

_$ vagrant provision_

5) As ferramentas do ambiente de desenvolvimento estarão dentro de _\<diretório do box\>/ambiente_