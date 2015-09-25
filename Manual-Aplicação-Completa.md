## Manual: criando uma aplicação completa

O objetivo deste manual é descrever os passos para a criação de uma aplicação completa que será utilizada nas disciplinas ministradas pelo professor [Erick Souza](lattes.cnpq.br/8320305785824832). A aplicação será construída conforme arquitetura da figura abaixo:

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app01.png)

### Configurações Iniciais

1) Execute o manual para a criação do ambiente de desenvolvimento

2) Execute o manual para criação de um EJB

3) Execute o manual para a realização de persistência com JPA

4) Execute o manual para a criação de um serviço RESTfull 

4.1) Associe o projeto Rest ao EAR criado no passo 2

4.2) Transfira a interface remota br.unifor.bean.MeuBeanRemote do cliente EJB para o módulo EJB

4.3) Transfira a entidade br.unifor.entity.Empregado do cliente EJB para o módulo EJB

4.4) Remova o cliente EJB, pois este não será mais necessário

4.5) Adicione o módulo EJB ao Build Path do projeto Rest

![](https://github.com/ericknilsen/aulas/blob/master/manuais/app/app02.png)


### Integrando Rest+EJB+JPA

5) No projeto Rest:

5.1) Crie a classe EmpregadoResource e implemente o código abaixo:

```java
package br.unifor.restful.resources;

import javax.ejb.EJB;
import javax.ws.rs.GET;
import javax.ws.rs.POST;
import javax.ws.rs.Path;
import javax.ws.rs.PathParam;
import javax.ws.rs.Produces;

import br.unifor.bean.service.MeuBeanRemote;
import br.unifor.entity.Empregado;
import br.unifor.restful.model.EmpregadoVO;

@Path("/empregado")
public class EmpregadoResource {
    
    @EJB(name="MeuBean")
    private MeuBeanRemote meuBean;
    
    @Path("{id}")
    @GET
    @Produces("application/json")
    public EmpregadoVO getEmpregado(@PathParam("id") Long id) {
        Empregado emp = meuBean.buscarEmpregado(id);
    
        EmpregadoVO empregadoVO = new EmpregadoVO();
        empregadoVO.setId(emp.getId());
        empregadoVO.setNome(emp.getNome());

        return empregadoVO;
    }
}
```

5.2) Crie a classe EmpregadoVO utilizando a anotação @XmlRootElement para representar objetos JSON

```java
package br.unifor.restful.model;

import javax.xml.bind.annotation.XmlRootElement;

@XmlRootElement
public class EmpregadoVO {
    
    private Long id;
    
    private String nome;

    //gets and sets
}
```

5.3) Insira um provider para realizar a injeção de dependência via @EJB

```java
package br.unifor.restful.util;

import com.sun.jersey.core.spi.component.ComponentContext;
import com.sun.jersey.core.spi.component.ComponentScope;
import com.sun.jersey.spi.inject.Injectable;
import com.sun.jersey.spi.inject.InjectableProvider;

import javax.ejb.EJB;
import javax.naming.Context;
import javax.naming.InitialContext;
import javax.ws.rs.ext.Provider;

import java.lang.reflect.Type;

/**
 * JAX-RS EJB Injection provider.
 */
@Provider
public class EJBProvider implements InjectableProvider<EJB, Type> {

    public ComponentScope getScope() {
             return ComponentScope.Singleton;
    }

    public Injectable<Object> getInjectable(ComponentContext cc, EJB ejb, Type t) {
             if (!(t instanceof Class)) return null;

             try {            
                 Context ic = new InitialContext();
                      
                final Object o = ic.lookup("java:global/ProjetoEAR/ModuloEJB/"+ejb.name());

                 return new Injectable<Object>() {
                       public Object getValue() {
                           return o;
                       }
                 };
             } catch (Exception e) {
                e.printStackTrace();
                return null;
            }
     }
}
```
