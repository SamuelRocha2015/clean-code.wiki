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