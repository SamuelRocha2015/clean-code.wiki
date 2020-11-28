# Classes

## Organização das classes

As classes devem começar com uma lista de variáveis, seguindo a ordem public, static, constans e em seguida private.
Os métodos públicos devem vir logo após as variáveis, e métodos privados logo após os métodos públicos que as evocam.

## Encapsulamento

Devemos tomar como prioridade manter nossos métodos private. Se um teste precise acessar um método ou variável específica, 
esse seria um ótimo motivo para torná-lo protected(estando no mesmo pacote) ou public. Perder o encapsulamento é a última opção.

## As classes devem ser pequenas!

Uma classe deve ser pequena e menor ainda. Medimos o tamanho da classes pelas suas responsabilidades

Exemplo:

    public class User {
        public String getUserId()
        public User createUser()
        public Payment getPayments()
        public Boolean isPaymentLimitDate()
    }

ou:

    public class User {
        public String getUserId()
        public User createUser()
    }

    public class Payment {
        public Payment getPayments()
        public Boolean isPaymentLimitDate()
    }

O nome de uma classe deve descrever bem o que ela faz, o nome de uma classe é a primeira forma de determinar o seu tamanho.
Devemos poder escrever a função de uma classe com pelo menos 25 palavras e sem usar as palavras "e", "se", "ou" ou "mais".
Se ao definir a função de uma classe aparecer uma dessas palavras, a classe provavelmente tem mais de uma responsabilidade.

## Princípio da responsabilidade única (SRP)

O Princípio da responsabilidade única afirma que uma classe deve ter só um motivo para mudar, ou seja, uma única responsabilidade.
Este conceito é um dos principais do desenvolvimento OO, e o mais ignorado por desenvolvedores que temem muitas classes em suas aplicações,
mas um sistemas com classes pequenas não é tão grande ou complexo de entender do que pequenas classes grandes.

## Coesão

Uma classe em que cada variável ou instância é usada por pelo menos um método é totalmente coesa.
Algumas vezes, ao tentar manter os métodos pequenos pode ter como consequência a criação de instâncias usadas por sequência de métodos,
Nesse caso é preciso tentar separar os métodos em uma ou duas classes para que todas elas se tornem mais coesas.

### Manutenção de resultados coesos em muitas classes pequenas

Quando uma classe perder a coesão, crie outra!
Separar métodos grandes em pequenas normalmente nos possibilita a criação de outras classes, isso nos dá uma melhor organização e estrutura.

## Princípio da Injeção de Dependência (DIP)

O Princípio da Injeção de Dependência diz que nossas classes devem depender de abstrações e não de classes concretas.
Com o desenvolvimento OO aprendemos que existem classes concretas que contém implementações e classes abstratas que representam um conceito.

Dependência sobre classes concretas podem impactar no comportamento da classe em seus testes, já que classes concretas são passíveis a mudanças. Podemos criar interfaces ou classes abstratas, que representam apenas um conceito para diminuir esse impacto.



            



