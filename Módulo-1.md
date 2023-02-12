## O que é e porque utilizar Spring boot

**Agilidade no desenvolvimento**

O fato de ele ter um servidor de aplicativo embutido (tomcat), facilita muito pois o desenvolvedor não precisa de baixar e configurar um servidor da aplicativo com o JBoss, além do tomcat subir mais rápido...

**Menores custos nos ambientes**

Por conta do spring boot já ter um servidor embutido, a empresa não irá precisar de arcar com custos de licença de um grande servidor de aplicativo como o WebSphere da IBM e o WebLogic da Oracle

**Benefícios do DevTools**

Quando é alterado qualquer arquivo java ou alteração no properties, o Spring boot é reinicializado automaticamente

## O que é e porque utilizar o @Bean

O bean é uma configuração que sobe junto com o Spring que irá possibilitar qua a classe que esteja com esta anotação seja instanciada

**Esteriótipos do bean @Component**

@Configuration, @Service, @Repository, @Controller

## Exemplos práticos

**Chamando a api rest para gerar um log**

`curl -i http://localhost:8080/log`