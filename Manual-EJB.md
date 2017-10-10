## Manual: criando uma aplicação com EJB

1) Crie um Enterprise Application Project

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ejb/ejb01.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ejb/ejb02.png)

2) Crie um EJB Project 

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ejb/ejb03.png)

2.1) Não esqueça de acrescentar o projeto EJB ao EAR

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ejb/ejb04.png)

3) Crie um Session Bean remoto dentro do módulo EJB

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ejb/ejb05.png)

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ejb/ejb06.png)

4) No ModuloEJBClient edite a interface MeuBeanRemote e acrescente a assinatura:

```java
public String helloWorld();
```

5) Acrescente a implementação do método na classe MeuBean

```java
package br.unifor.bean;
import javax.ejb.Stateless;

@Stateless
public class MeuBean implements MeuBeanRemote {

    @Override
    public String helloWorld() {        
        return "Ola mundo!";
    }
}
```

6) Crie uma classe no cliente para acessar o EJB:

```java
package br.unifor.principal;

import javax.naming.NamingException;
import br.unifor.bean.MeuBeanRemote;
import br.unifor.util.JndiUtils;

public class Principal {

    public static void main(String[] args) { 

        try {
            MeuBeanRemote bean = JndiUtils.lookup("ProjetoEAR/ModuloEJB/MeuBean!br.unifor.bean.MeuBeanRemote");

            System.out.println(bean.helloWorld());
        } catch (NamingException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
        }
    }
}
```

6.1) A classe br.unifor.util.JndiUtils contém um método que realiza as configurações de lookup para o JBoss:

```java
package br.unifor.util;

import java.util.Hashtable;

import javax.naming.Context;
import javax.naming.InitialContext;
import javax.naming.NamingException;

public class JndiUtils {
    
    @SuppressWarnings("unchecked")
    public static <T> T lookup(String name) throws NamingException {
        @SuppressWarnings("rawtypes")
        Hashtable env = new Hashtable();
        env.put(Context.INITIAL_CONTEXT_FACTORY,"org.jboss.naming.remote.client.InitialContextFactory");
        env.put(Context.URL_PKG_PREFIXES, "org.jboss.naming:org.jnp.interfaces");
        env.put(Context.PROVIDER_URL,"http-remoting://localhost:8080");
        env.put(Context.SECURITY_PRINCIPAL, "user");  
        env.put(Context.SECURITY_CREDENTIALS, "treinamento");
        env.put("jboss.naming.client.ejb.context", true);
        Context context = new InitialContext(env);
        
        return (T) context.lookup(name);
    }
}
```

7) Antes de testar a aplicação, verifique se o Java Build Path do cliente possui as seguintes bibliotecas

![](https://github.com/ericknilsen/aulas/blob/master/manuais/ejb/ejb07.png)