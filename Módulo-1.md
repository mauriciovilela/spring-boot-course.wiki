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

## Vantagens de utilizar o Lombok

Muito utilizado para evitar repetição de código e aumentar a produtividade (boilerplate)

**Gerando o get() e set() automaticamente**

Com o @Data anotado nas classes, não precisa adicionar o get() and set() para cada propriedade

**Utilizar o design pattern Builder com o @Builder**

Maneira de criar objetos sem precisarmos de construtores e faz o set()

**Anotação @RequiredArgsConstructor no contrutor**

Maneira de criar objetos sem precisarmos de construtores e faz o set()

**Facilitar a escrita de logs com @Slf4j**

Na classe que tiver essa anotação, o objeto de log estará disponível set utilizado `log.info("hello world")`, não precisa de criar uma variável e instanciar o objeto.

## Gestão de dependências

Temos duas formar de fazer a gestão de dependências no spring, utilizando o Gradle o Maven. No projeto nós optamos pelo Gradle.

O gradle faz toda gestão das bibliotecas que serão utilizas no seu projeto, juntamente com as suas versões.