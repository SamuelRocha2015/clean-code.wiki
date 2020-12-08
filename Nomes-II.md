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


