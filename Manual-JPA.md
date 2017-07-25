## Manual: Persistência com JPA


### Criando um banco de dados

1) Para criar um banco de dados no Postgres, abra um terminal e digite:

_$ pgadmin3_

2) Conecte-se ao SGBD e crie um banco de dados:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jpa/jpa01.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jpa/jpa02.png)

### Configurando um datasource

1) Baixe a versão mais atual do [driver JDBC para Postgres](https://jdbc.postgresql.org/download.html).

2) Copie o jar do driver JDBC (neste caso, postgresql-9.1-903.jdbc4.jar) para a pasta $JBOSS_HOME/standalone/deployments.

3) Entre no console de administração do JBoss para criação de um Data Source, acessando o endereço [http://localhost:8080/](http://localhost:8080/)

4) Insira as credenciais de acesso e clique em Administration Console:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ambiente/ambiente05.png)

5) Selecione o caminho _Configuration -> Subsystems -> Datasources -> NonXA_:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jpa/jpa04.png)

6) Clique em Add e informe o nome e o nome JNDI:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jpa/jpa05.png)

7) Selecione o driver JDBC utilizado:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jpa/jpa06.png)

8) Informe os dados da conexão:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jpa/jpa07.png)

9) Habilite o datasource criado:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jpa/jpa08.png)

10) Teste a conexão:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/jpa/jpa09.png)


### Testando uma aplicação

1) Execute o [manual para a criação de um EJB](https://github.com/ericknilsen/aulas/wiki/Manual-EJB)

2) Crie o arquivo persistence.xml dentro do diretório META-INF do Módulo EJB:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence xmlns="http://java.sun.com/xml/ns/persistence"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://java.sun.com/xml/ns/persistence
    http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
    version="2.0">
    <persistence-unit name="ExemploPU">
        <provider>org.hibernate.ejb.HibernatePersistence</provider>
        <jta-data-source>java:/TreinamentoDS</jta-data-source>
        <class>br.unifor.entity.Empregado</class>        
        <properties>
            <property name="hibernate.hbm2ddl.auto" value="update" />
            <property name="hibernate.dialect" value="org.hibernate.dialect.PostgreSQLDialect" />
            <property name="hibernate.show_sql" value="true" />
            <property name="hibernate.format_sql" value="true" />
            <property name="hibernate.use_sql_comments" value="false" />
        </properties>
    </persistence-unit>
</persistence>
```

3) No projeto ModuloEJBClient, crie a entidade:

```java
package br.unifor.entity;

import java.io.Serializable;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.Id;

@Entity
public class Empregado implements Serializable {
        
    private static final long serialVersionUID = 1L;

    @Id
    @GeneratedValue
    private Long id;
    
    private String nome;

    //gets and sets    

}
```

4) Na interface MeuBeanRemote, adicione a assinatura:

```java
public void inserirEmpregado(Empregado empregado);
```

5) Implemente o método no bean MeuBean do módulo EJB, usando anotações para fazer as injeções de dependência

```java
package br.unifor.bean;

import javax.ejb.EJB;
import javax.ejb.Stateless;
import br.unifor.dao.EmpregadoDAO;
import br.unifor.entity.Empregado;

@Stateless
public class MeuBean implements MeuBeanRemote {
    
    @EJB
    private EmpregadoDAO empregadoDAO;
    
    @Override
    public String helloWorld() {
        return "Hello world";
    }

    @Override
    public void inserirEmpregado(Empregado empregado) {
        empregadoDAO.insere(empregado);        
    }

}
```

6) Implemente o EmpregadoDAO para persistir os dados, usando anotações para fazer as injeções de dependência

```java
package br.unifor.dao;

import javax.ejb.Stateless;
import javax.persistence.EntityManager;
import javax.persistence.PersistenceContext;
import br.unifor.entity.Empregado;

@Stateless
public class EmpregadoDAO {
    
    @PersistenceContext
    private EntityManager manager;

    public void insere(Empregado empregado) {     
        manager.persist(empregado);
    }
}
```

7) No programa principal, adicione o código para acessar o método do EJB

```java
Empregado empregado = new Empregado();
empregado.setNome("Pedro");
bean.inserirEmpregado(empregado);
```