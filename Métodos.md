## Pequenos

Métodos devem ser pequenos e de fácil entendimento. Normalmente um método deve ter quatro linhas no máximo.

## Blocos e Endentação

Blocos dentro de instruções `if, else, while` e outros devem ter apenas uma linha, sendo assim seu nível de endentação deve ser de no máximo um ou dois. Isso é claro facilita a leitura e compreensão dos métodos. 

## Devem Fazer Apenas uma Coisa

Se o método é responsável por calcular um valor, ele deve fazer apenas isso, a separação de responsabilidade deve ser aplicada e levada ao pé da letra. Caso necessário encapsule códigos, criando novos métodos, separando as responsabilidades do que cada um deve fazer, abstraindo mais seu código.

Exemplo:

    public double generateTotalValue(double cartValue, double discount) {
           return cartValue - discount
    }

## Um Nível de Abstração por Função

Vários níveis de abtração dentro de uma função sempre geram confusão. Evite.

## Regra Decrescente

O código é um texto e deve ser lido como tal, quando pegamos um código para ler, queremos ler igual um livro, de cima para baixo. As funcões (métodos) devem ser seguidas pelas outras no próximo nível, de forma que fique fácil se manter uma sequência quando um código abstrato esteja sendo lido.

Exemplo:

    public String generateText() {
         int leftLimit = 97;
         int rightLimit = 122;
         int targetStringLength = 10;
         return generateRandomAlphabeticText(leftLimit, rightLimit, targetStringLength);
    }
    
    public String generateRandomAlphabeticText(int leftLimit, int rightLimit, int targetStringLength) {
       Random random = new Random();
       return random.ints(leftLimit, rightLimit + 1).limit(targetStringLength).collect(StringBuilder::new, 
              StringBuilder::appendCodePoint, StringBuilder::append).toString();
    }

## Use nomes descritivos

### Princípio de Ward

> Você sabe que está trabalhando em um código limpo quando cada método faz o que você esperava que fizesse. 

Boa parte do seu trabalho para satisfazer esse princípio vai ser em escolher bons nomes. Quanto menor e mais focado for o método mais fácil vai ser escolher bons nomes.


### Regras para bons nomes de métodos 

**01:** Quanto menor e mais centralizada uma função, melhor para nomeá-la

**02:** Melhor nomes extensos e significativos que nomes curtos e enigmáticos

**03:** Não se preocupe em gastar tempo ao escolher um nome, a economia vai ser bem maior lá na frente.

**04:** Se está insatisfeito com um nome, fale com sua equipe e o troque por um melhor, isso vai ser muito útil a longo prazo.

**05:** Seja consistente nos nomes - _includeSetup_, _includeSuiteSetup_, _includePage_ - Observe que usamos o prefixo _include_, algumas equipes são inconsistentes usam _include_, _insert_, _add_, etc. No mesmo projeto. Procure alertar seu time e ser consistente nos nomes.


## Parâmetros

A quantidade ideal de parâmetros em um método é:
* Idealmente não use parâmetros (0 parâmetros)
* Se não for possível, tente usar apenas 1 parâmetro
* Se não for possível, tente usar apenas 2 parâmetros
* Sempre que possível, evite usar 3 parâmetros (aqui já usamos objetos) 
* E nunca use 4 parâmetros ou mais (aqui a leitura já fica difícil)

Quanto mais parâmetros você tem mais difícil fica...

* A leitura do seu método
* A escrita dos seus testes 
* Manter o método fazendo só uma coisa

### Parâmetros de saída

Parâmetros de saída devem ser evitados. Caso o método precise alterar o estado de algum objeto, faça alterar o estado do objeto que ela pertence.

Exemplo:

    public void appendFooter(StringBuffer report)

Isso é um interrupção do raciocínio e deve ser evitado, seria melhor:

    report.appendFooter()

### Regras para parâmetros 

**01:** Sempre que possível use variáveis locais dentro da função ao invés de recebê-las por parâmetros.

**02:** Quanto menos parâmetros mais fácil escrever testes para sua função.

**03:** Quanto menos parâmetros menos o programador vai precisar ficar decorando o que foi que uma função mandou para outra.

**04:** Evite parâmetros de saída, procure usar o return no lugar de um parâmetro de saída


## Métodos Mônades (Métodos com 01 parâmetro)

Existem 2 formas de se trabalhar com um único parâmetro:

**01:** Você pode estar fazendo uma pergunta:

      boolean fileExists("MyFile")

**02:**  Você pode trabalhar em cima daquele parâmetro, transformando-o em outra coisa e retornando 

      InputStream fileOpen("MyFile")

Sabendo dessas duas formas, ao escrever um método com o1 parâmetro:

* Evite métodos mônades que não sigam esses padrões.
* Escolha nomes e contextos com atenção.
* Se seu método vai transformar o parâmetro de entrada, o resultado deve aparecer como um retorno `return`.


## Não use Parâmetros Lógicos (Flag Argument)

Passar flags (parâmetros booleanos) para uma função é uma prática horrível. 

Observe o exemplo abaixo:

    public Booking book (Customer customer, boolean isPremium) { 

O que faz o parâmetro `isPremium`?  De cara vemos que o método vai fazer mais de uma coisa.

Outro problema de usar parâmetros lógicos é que mais cedo ou mais tarde você adicionar outra flag como parâmetro e deixar seu método cada vez mais complexo. 

    public Booking book (Customer customer, boolean isPremium, boolean isADM, boolean hasTicket ) { 

**Leia mais sobre Flag Argument [aqui](https://martinfowler.com/bliki/FlagArgument.html).**


## Métodos Díades (Métodos com 02 parâmetros)

* Métodos com 02 parâmetros sempre são mais difíceis de ler que com apenas 01.

* Às vezes, um parâmetro é mais importante que outro, então de forma inconsciente, passamos a ignorar o menos importante e começamos a criar bugs.

* Sempre que possível, converta díades (02 parâmetros) em mônades (01 parâmetro).

## Métodos Tríades (Métodos com 02 parâmetros)

* Métodos com 03 parâmetros são mais difíceis de ler que com 02

* Sempre que possível, converta tríades (03 parâmetros) em díades (02 parâmetros).


## Evite efeitos colaterais

Um efeito colateral é quando uma função deve fazer uma coisa, mas ela também faz outras coisas.
Observe o exemplo abaixo:

    public void save (Booking book) { 

O que será que faz o método save?

Agora ao ler o método você descobre que ele salva o book no banco de dados, envia um e-mail para o cliente e notifica o hotel sobre o book.

Isso são efeitos colaterais, você achava que ia somente salvar no banco de dados, mas outras coisas acontecem ali dentro o que vai facilitar a criação de bugs. 


Quem chama seu método não espera efeitos colaterais. Efeitos colaterais são difíceis de descobrir e causam "bugs cabeludos".

## Separação comando-consulta

Um método deve responder algo (traz informações sobre o parâmetro) ou fazer algo (altera o parâmetro), mas nunca deve fazer os dois. 

    public boolean set(String attr, String value)


O que faz o método acima? Ele altera o parâmetro value? E o que é esse retorno boolean?  

Evite esse erro, seu método altera um parâmetro ou traz informações sobre um parâmetro?

## Prefira exceções a retorno de código de erros

Evite escrever métodos que retornam códigos de erro em vez de retornar uma exceção.
Essa é considerada uma má prática, pois o seu chamador vai ter que criar várias estruturas para validar qual código de erro foi retornado. 

Imagine se você escrevesse o método abaixo:

    //...
        return "PARAM_INVALID";
    //...
        return "NOT_FOUND";
    //...
        return "OK";

Agora pense, quantas validações quem chama o seu método vai precisar fazer? E se esses códigos mudarem? E se a equipe não seguir o padrão dos erros? 

Nesses casos, procure retornar as exceções da própria linguagem, em vez de usar códigos de erros criados pelo próprio time. 

## Extraia os blocos try-catch

Blocos try-catch requerem mais atenção do leitor, então procure extrair eles para um método separado:

Exemplo sem extrair o bloco try-catch:

     public void delete(Page page) {
         try {
            deletePage(page);
            registry.deleteReference(page.name);
            configKeys.deleteKey(page.name.makeKey());
         } catch (Exception e) {
            logger.log(e.getMessage());
         }
     }


Exemplo com bloco try-catch separado em um método:

     public void delete(Page page) {
         try {
            deletePageAndAllReferences(page);
         } catch (Exception e) {
            logError(e);
         }
     }

Qual dos dois exemplos acimas é mais simples?

O exemplo acima é simples, mas garanto que você já escreveu blocos try-catch mais complexos que esse. Por isso, a extração do try-catch é sempre uma boa prática. 

Não trate o erro dentro do seu método, senão ele vai fazer 2 coisas. Se precisar tratar um erro, chame um outro método que será responsável por esse tratamento. Assim, cada método vai fazer só uma coisa. 


A medida que o sistema vai crescendo é comum ver o mesmo tratamento de erros duplicados pelo código. Se você faz o tratamento sempre em um método separado, as chances dessa duplicação diminuem. 

Observe os exemplos abaixo:

Exemplo com o tratamento dentro do próprio método:

    try {
        readFailingFile();
    } catch (FileNotFoundException ex) {
        try {
            new File(fileName).createNewFile();
            readFailingFile();            
        } catch (IOException ioe) {
            throw new RuntimeException("BusinessException: even creation is not possible.", ioe);
        }
    }


Exemplo com o tratamento fora do método:

    try {
        readFailingFile();
    } catch (FileNotFoundException ex) {
       createNewFile()
    }

Observe que no segundo o exemplo o código fica muito mais enxuto e fácil de entender.


## Evite repetição de código
A repetição é uma das principais portas de bugs que pode existir no seu projeto. Por isso tenha bastante cuidado com códigos repetidos.

Existem 03 tipos de repetição de código:

* Dois códigos exatamente iguais
* Dois códigos parecidos, mas que fazem exatamente a mesma coisa
* Dois códigos diferentes, mas que fazem exatamente a mesma coisa

O primeiro tipo de duplicação é fácil de achar, os outros dois já são mais difíceis, mas precisamos ficar de olho. 

Se por algum motivo você precisa duplicar código, então significa que seu projeto de classes falhou. 


## Como escrever bons métodos?

A escrita de um método é como a escrita de um artigo.

* Primeiro você coloca suas ideias no papel.
* Depois você estrutura suas ideias.
* E por fim faz várias sessões de refinamento até ter um artigo claro, fácil de ler e objetivo. 

Você pode usar essa mesma regra para escrever seus métodos. 

