# Nomes 

## Use Nomes que Revelem seu Propósito

Escolher bons nomes leva tempo, mas economiza mais, e troque os nomes quando encontrar melhores.
O nome de uma variável deve dizer o porque ela existe, o que faz e como ela é usada.

Exemplo:
    int n; //número do contrato

Se uma variável precisa de um comentário então ela não revela seu propósito.
Escolher nomes que revelem o seus propósitos facilita a leitura e alteração do código.
    
Exemplo:
    int conrtactNumber; 

## Evite informações erradas

Os desenvolvedores devem ter cuidado para não passar informações falsas ou confusas.
Deve-se evitar o uso de palavras e abreviações que possam desviar do significado.

Exemplo:
    String pi;

Seria melhor:
    String productImage;

## Faça distinções significativas

Evite usar nomes sequenciais como por exemplo a1, a2. Essa é uma má prática e vai contra a seleção de nomes expressivos.
Palavras comuns também são formas não expressivas como ProductInfo e ProductData, esse é um ótimo exemplo de nomes distintos que não dizem nada de diferente.

O nome de uma variável jamais deve conter o nome variável ou o tipo a ela relacionado.

Exemplo:
    String nameString;

Seria melhor:
    String name;

Será que `name` poderia ser um Integer? Se esse for o caso então estaria violando a regra de passar informações incorretas.

## Use nomes pronunciáveis

Use nomes de fácil entendimento e pronuncia, se for complicado de pronunciar certa palavra não a use.

# Use nome passível de busca

Nomes com uma letra possuem o problema de serem difíceis de localizar, o mesmo vale para letras comuns(a,b,c,e) e provavelmente aparecerá em todo o seu código.
Nomes longos ganham vantagens sobre os curtos, pois são fáceis de localizá-los. O tamanho de um nome deve ser proporcional ao tamanho do escopo.

## Evite codificações

O desenvolvedor já tem que lidar com muita codificação e palavras-chave no seu dia a dia, então codificar informação é uma má prática que atrapalha a manutenção e entendimento do código. Esses nomes raramente são pronunciáveis e trazem uma sobrecarga mental desnecessária para a resolução do problema.

## Interfaces e implementações

Há casos específicos para codificação, se você tem uma interface, não tem a necessidade de codificação. 

Exemplo:
    public interface IUserService

O `I` é uma informação desnecessária,não preciso informar que estou passando uma interface. 

Seria melhor:
    public interface UserService;

Por tanto uma boa prática é a codificação da implementação da sua interface, e é de preferência chamá-la de UserServiceImp.

## Evite mapeamento mental

Os desenvolvedores não devem traduzir mentalmente os nomes que você escolheu. Seria muito difícil lembrar que o `r` minusculo representa uma url da sua aplicação ou significado de siglas, então a clareza é fundamental.

## Nomes de Classes

Os nomes de classes e objetos devem ter nomes com substantivos como `Cliente`, `Conta` e `AnaliseEndreco`.

## Nomes de Métodos

Os nomes de métodos devem ter verbos como `efetuarTransferencia`, `excluirTransferencia`, `salvar`. 

**Regra Geral** 

É uma boa prática usar: 
* `get` para um método que retorna uma informação.
* `set` para um método que faz uma alteração.
* `is` para um método que faz retorna um `boolean`.

## Não dê uma de espertinho 

Nomes com piadas internas ou brincadeiras tendem a se perder no tempo e deixando a sua manutenção mais dificil a medida que a equipe muda. 

## Use (apenas) uma palavra por conceito

Escolha uma palavra para cada conceito abstrato e fique com ela (você e seu time).

É confuso ter os métodos "pegar", "recuperar" e "obter" como métodos equivalentes para domínios diferentes, como lembrar qual método pertence a cada classe?  

Se todos esses métodos tem o conceito de "pegar algo", utilize apenas uma palavra para todos, se for escolher a palavra "pegar", use "pegar" em todos os lugares. se for escolher a palavra "recuperar", use "recuperar" em todos os lugares. Mas não use palavras diferentes para o mesmo conceito.

## Não faça trocadilhos

Não use a mesma palavra para dois conceitos diferentes, se são coisas diferentes, devem ter nomes diferentes.

## Use nomes a partir do Domínio da Solução (implementações)

Se você encontra o nome `AccountVisitor` de cara você entender que se trata do padrão *Visitor*, o mesmo ocorre em `EntityManagerFactory` (padrão *Factory*), ou ainda em `AccountsSort` (*ordenação* das contas).

Então, sempre que possível, use nomes a partir do domínio da solução. Pode usar termos de informática, nomes de algoritmos, nomes de padrões, termos matemáticos, etc.

Use esse padrão para implementações "à la programador", ou seja, em soluções técnicas.

## Use nomes do Domínio do Problema (Negócio)

**Sempre** use as mesmas palavras usadas no pelo cliente.  
No DDD, isso é o que chamamos de [linguagem ubíqua](https://martinfowler.com/bliki/UbiquitousLanguage.html).

Usar os mesmos termos que o cliente usa, evita muitos problemas de comunicação. Fica mais fácil de ter uma conversa entre stakeholder e programador. 

Isso também ajuda na hora da manutenção, pois o programador pode procurar o Product Owner ou o especialista no negócio para entender determinado termo/conceito.


Por exemplo, se o algoritmo vai sincronizar os débitos do usuário com o BACEN (banco central), enriqueça seu código com termos da linguagem do negócio.

Outro exemplo, que passei na pele, se o cliente classifica os produtos por *TAG*, se o analista de requisitos também chama de *TAG*, se o PO também os fala *TAG*, por quê o código vai chamar uma *TAG* de *CATEGORIA* ou *SEÇÃO*? 

Isso fica ainda pior quando o cliente usa um nome, o analista usa outro, o back-end usa outro, o front-end outro, o QA outro, etc. Acredite, é uma loucura colocar essa galera numa sala para conversar...

**Use os mesmos nomes que o cliente!!!**

## Adicione um contexto significativo

Atributos e métodos devem fazer parte de um contexto maior, ou seja o da classe, escolha nomes também pensando no Contexto.

Observe o exemplo abaixo:

    public class User {
        private String name;
        private String number;
        private String state;   
        //...
    }

O que significa `number` e `state`? Neste exemplo estamos guardando as informações do endereço do usuário. 

Observe que esses atributos estão sem contexto, quem der manutenção nisso, vai precisar olhar duas vezes.

Procure sempre dar o contexto para seus atributos e métodos. O exemplo acima ficaria melhor da seguinte forma:

    public class User {
        private String name;
        private String addressNumber;
        private String addressState ;   
        //...
    }

Agora você tem um contexto, fica mais a leitura.
Embora, para esse exemplo, o ideal seria usar composição:

    public class User {
        private String name;
        private Address address;
        //...
    }

    public class Address {
        private String number;
        private String state;   
        //...
    }

Na classe `Address` os atributos `number` e `state` fazem todo sentido, estão num contexto apropriado. 
Fica bem mais fácil a leitura. 

## Não adicione contextos desnecessários 

Não precisa exagerar nos contextos. 

Por exemplo, se você trabalha no sistema *SGD*, não nomeia suas classes com o prefixo *SGD*, como `SGDAccount` ou `SGDUser`…


