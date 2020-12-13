# Formatação

## O Objetivo da formatação

Saber formatar o código de maneira clara vai muito além do "fazer funcionar", já que as funcionalidades que você cria hoje serão modificadas amanhã.
Sejamos claros e legíveis para que as mudanças futuras sejam eficientes, e essa é a primeira regra de um desenvolvedor profissional.

## Formatação vertical

### Tamanho vertical

Apesar do tamanho do arquivo estar relacionado ao tamanho da classe, vamos considerar apenas o tamanho do arquivo.
O ideal é que sejam códigos entre 200 a 500 linhas. Embora essa regra não seja fixa, vale lembrar que arquivos pequenos são mais fáceis de entender.

### A metáfora do jornal

Pense em um jornal, você o lê verticalmente e no início você espera saber exatamente do que a matéria se trata para saber se quer ler ou não.
Um jornal é composto por muitos artigos, mas a maioria são de textos pequenos e outros um pouco maiores. Muito poucos possuem textos que ocupam a página toda, isso torna o jornal apresentável.

Queremos que o código seja como um jornal, com nomes descritivos para sabermos se estamos no módulo certo. 
As partes superiores do código devem conter funções de alto nível e conforme vamos nos movendo para baixo devem encontrar os detalhes nas funções de níveis mais baixos.

### Espaçamento vertical entre conceitos

Praticamente todo código é lido da esquerda para a direita e de cima para baixo. Cada linha representa expressões ou estruturas e cada uma dessas representa um pensamento completo, e esses pensamentos devem ser separados por uma linha em branco.

Exemplo:

    public User getUserById(Sting id){
        return userRepository.findById(id);
    }

     public List<User> getUsers(){
        return userRepository.findAll();
    }

### Continuidade vertical

Linhas de código que estão intimamente relacionadas devem aparecer unidas.

Exemplo:

    public class TheaterService {
        private final TheaterRepository theaterRepository;
        private final TheaterFactory theaterFactory;

        public User getUserById(Sting id){
            return userRepository.findById(id);
        }

## Distância vertical

**Declaração de variáveis**

Devemos declarar as variáveis o mais próximo de onde serão usadas, em funções pequenas as variáveis devem estar no topo.

**Variáveis de instância**

Já as variáveis de instante, devemos declará-las no início da classe. Com isso, essas variáveis devem permanecer sem distanciamento vertical, já que elas serão usadas, provavelmente, por todas as funções da classe.

**Funções dependentes**

Quando uma função se chama outra, elas  devem estar verticalmente próximas e a que chama deve ficar acima da que foi chamada.

Exemplo:

    public String getUserNameById(Sting id){
        User user = getUserById(Sting id)
        return user.getName();
    }

    private User getUserById(Sting id){
        return userRepository.findById(id).orElseThrow(ObjectNotFoundException::new);
    }

**Afinidade conceitual**

É preciso levar em consideração a conversão de nomes usados para os métodos ou variáveis e suas tarefas básicas, se ocorrer afinidades nesses cenários, esses métodos ou variáveis precisam estar juntos.

## Ordenação vertical

Para facilitar a leitura, sempre que possível, um método de outro que depende dele. 
Por exemplo, se dentro do método A, você chama o método B, idealmente, método B deve estar logo abaixo do método A. Isso facilita muito a leitura, pois o programador não vai ficar perdido procurando os métodos na classe.

A regra é deixar os métodos de uma classe sempre perto, o método que chama em cima e o método chamado embaixo.

## Formatação horizontal

Qual deve ser o tamanho de uma linha de código? Quantos caracteres você deve colocar em uma linha?

Não há uma regra muito específica, mas podemos seguir algumas ideias:

- Não escreva uma linha que passe da metade da tela  (alguma IDEs criam uma linha na metade do seu monitor, não ultrapasse a linha). 
- Escreva entre 80-120 caracteres

## Alinhamento horizontal

Observe o exemplo abaixo:

    public class Customer {
    
        private     int                 id;
        private     String              firstName;
        private     String              lastName;
        private     String              email;
        private     String              phone;
        private     String              code;
        private     Account             account
        private     List<Address>       addresses;
        private     List<Document>      documents;
    

A ideia parece ser boa, mas na verdade esse alinhamento horizontal atrapalha a leitura, você passa a focar muito mais no nome dos atributos do que nos tipos, assim o programador vai ter que voltar para entender qual é o tipo de um determinado atributo.
 

O ideal seria: 


    public class Customer {
    
        private int id;
        private String firstName;
        private String lastName;
        private String email;
        private String phone;
        private String code;
        private Account account
        private List<Address> addresses;
        private List<Document> documents;
    

## Indentação

Uma classe é uma hierarquia de instruções. 
As linhas ficam dentro dos blocos de instrução (if, while, for...), os blocos ficam dentro dos métodos, os métodos ficam dentro da classe...

Por isso, **SEMPRE** use a indentação para deixar visivel essa hierarquia e facilitar a vida do seu colega que vai ler esse código.

**Mas eu vou usar TAB ou SPACE ?**
Essa é um debate comum, o mais importante é **use a indentação que o seu time combinar**.

## Regra de equipes

Todo programador tem as suas regras de formatação. Mas se você está trabalhando em equipe **você deve seguir as regras da sua equipe**.

Se há algo que você não concorda, converse com o time, mostre seu ponto de vista, explique, argumente, mas não seja o quebra regras. O projeto não pode ser codificado como por um bando de loucos, onde cada parte do código é de um jeito. 

Se o código tem vários padrões, logo o código não tem padrão nenhum. 
