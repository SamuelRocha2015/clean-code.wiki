# Comentários

Ao fazer uso de comentários, estamos tentando compensar o fracasso que tivemos em nos expressar no código.

## Comentários compensam um código ruim

Quando construímos uma código bagunçado em que precisa ser explicada através de comentário é melhor limpar o seu código.

Exemplo:

    //Verifica se o usuário tem todos os acessos
    if(user.flags.equals(ACCESS_FLAG) &&  user.isActive)

ou isso:

    if(user.isAccess)

## Comentários bons

Alguns comentários são benéficos e necessários, mas precisamos lembrar que o melhor comentário é aquele em que o desenvolvedor arrumou uma forma de não escrevê-lo.

## Comentários legais

Padrões de programação corporativa nos levam a necessidade de certos comentários por questões legais.

Exemplo:

    //Direitos autorais(C) 2019,2020
    //Todos os direitos reservados
    //Distribuido sob termos da licença

## Comentários informativos

Dependendo do cenário, às vezes é prático colocarmos comentários para explicarmos informações básicas.

Exemplo:

    //Retorna uma instância do Responder sendo testado.
    protected abstract Responder responderInstance()

Mesmo assim ficaria, uma solução melhor seria o nome do método transmitir o seu comportamento.

## Explicação da intenção

Algumas vezes os comentários vão além de expressar as informações de implementação, eles podem servir para justificar a intenção.

Exemplo:

    //Essa foi a única forma de verificar se os últimos 1000
    //acessos do usuário específico tiveram sucesso
    for(int i = 0; i<1000; i++);    

## Esclarecimento

Algumas vezes é válido traduzir o significado de alguns parâmetros ou valores retornados, principalmente se fizer parte de alguma biblioteca padrão ou código que não se possa modificar

Exemplo:

    if(name.compareTo(user.getName()) == 0) //name == user.getName()

## Alerta sobre concequências

Podemos alertar outros desenvolvedores sobre certas consequências implementadas.

Exemplo:
    
    //Não executar teste a menos que tenha tempo disponível
    
Provavelmente há melhores opções do que a esse comentário, o jUnit4 nos traz a annotation @Ignore com uma string,o jUnit5 com o @DisplayName também passando uma string, seriam boas escolhas dependendo da situação, mas o comentário do exemplo acima
é uma solução efetiva para o cenário proposto e evitará equívocos em prol da eficiência.

## Comentário TODO

Comentário TODOs muitas vezes é uma ótima escolha para tarefas que os desenvolvedores acham que devem ser implementadas ou melhor desenvolvidas.

Exemplo:

    //TODO Refatorar método com base nos novos padrões de desenvolvimento

## Destaque

Comentários podem ser usados para algum comportamento importante que pareça irrelevante.

Exemplo:

    Stream<Card> cards = user.getCards().stream()
            .filter(card -> card.getType().equals("Payment"));
    //a função filter é importante para extrair apenas o cartão para o timo de pagamento correto

## Javadocs em APIs públicas

Os javadocs em APIs públicas nos ajuda no seu entendimento e fluxos. Se estiver criando uma API considere escrever um bom javadoc para ela, mas lembre das outras dicas desse capítulo e tomar cuidado com comentários ruins ou não atualizados.

## Comentários ruins

A grande maioria dos comentários são comentários ruins, normalmente usados como justificativa para falta de decisão e de clareza ao código.

## Murmúrio

Evite comentários que só você possa interpretá-lo, para que o próximo desenvolvedor não precise percorrer a lógica implementada para entender o seu comentário.

## Comentários Redundantes

Comentários em métodos simples, de entendimento rápido ou bem nomeadas, se tornam redundantes e não justificados.

Exemplo:

    //Verifica se o usuário é maior de idade
    public Boolean checkAgeLimit()

## Comentários enganadores

Devemos ter cuidado com as afirmações a serem passadas no comentário assim como a atualização da mesma, para sempre serem precisos e não redundantes.

## Comentários Imperativos

É errado afirmar que todo método precisa de um Javadoc ou toda variável um comentário, isso pode embaralhar o código e com o tempo correr o risco de passar informações falsas e 
mentirosas, por tanto, se torna necessário analisar cada caso.

## Comentários longos

Após editar um módulo, alguns desenvolvedores optam por apontar essa modificação em comentários em seu início, o que é uma prática ruim, pois com o tempo os comentários se transformam em um amontoado de textos, e boa parte dele não condizente com o sistema atual. Hoje em dia temos as ferramentas de versionamento que nos ajudam a evitar esse cenário.

## Comentários ruidosos

São comentários que dizem o óbvio e não fornecem informações importantes.

Exemplos:

    //Dia do mes.
    private int dayOfMonth;


    //Soma dois inteiros
    public int soma(int num1, int num2) {
        //...
    }

### Ruídos assustadores
Os javadocs também podem ser ruidos no código. Qual o objetivo dos Javadocs abaixo?


    /** Nome. */
    private String name;

    /** The version. */
    private String version.

    /** Nome da Licenca. */
    private String licencaName;
    
    /** Versão. */
    private String info;
    
Percebeu os erros?    

### Não use comentários onde pode usar um método ou variável

Veja o exemplo abaixo:

    // Verifica se o funcionário é elegível para todos os benefícios
    if ((employee.flags && HOURLY_FLAG) && (employee.age > 65))
    
            

O programador poderia apenas ter usado uma variável ou método:

    if (employee.isEligibleForFullBenefits())

### Marcadores de posição

Veja alguns exemplos de marcadores

Exemplo 1:

    // ========== Métodos privados ============== //
    
Exemplo 2:        

    //  Cálculos ///////////////////////////

Exemplo 3:       
     
    // ************** Constantes ************** //

Marcadores apenas sujam o código.


Créditos e autoria

O seu sistema de controle de versão sabe quem adicionou o quê e quando. Então não use comentários de créditos e autoria:

    /* Adicionado por Joãozinho */

A mesma regra se aplica para o controle de demandas:

    /* JIRA - #33360 - 20/12/2020 */

### :warning: Código dentro de comentários 

Com certeza essa é uma das piores práticas que um programador pode comenter. 
Veja o exemplo a seguir:

    
    InputStreamResponse response = new InputStreamResponse();
    response.setBody(formatter.getResultStream(), formatter.getByteCount());
    // InputStream resultsStream = formatter.getResultStream();
    // StreamReader reader = new StreamReader(resultsStream);
    // response.setContent(reader.read(formatter.getByteCount()));
    
O que são essas três linhas comentadas? Será que alguém se esqueceu de removê-las? Será que elas são importantes para o código? Será que alguém vai precisar disso no futuro? 

Ao ver isso nenhum programador vai mexer nesse comentário e isso vai virar lixo que ninguém nunca vai limpar. 
Pelo contrário, esse lixo só vai confundir a cabeça de quem trabalhar nesse trecho de código. 

Isso era útil na década de 60, mas acredite, hoje nossos sitemas de controle de versão são bem inteligentes.

### Comentários HTML
Usar código HTML em comentários é extremamente bizarro, pois deixa o comentário ainda mais poluente.

Veja o exemplo:

        
    /**
     * Task to run tjdd tests.
     * This task runs tjdd tests and publishes the results.
     * <p/>
     * <pre>
     * Usage:
     * &lt;taskdef name=&quot;execute-tjdd-tests&quot;
     * classname=&quot;tjdd.ant.ExecuteFitnesseTestsTask&quot;
     * classpathref=&quot;classpath&quot; /&gt;
     * OR
     * &lt;taskdef classpathref=&quot;classpath&quot;
     * resource=&quot;tasks.properties&quot; /&gt;
     * <p/>
     * &lt;execute-tjdd-tests
     * suitepage=&quot;FitNesse.SuiteAcceptanceTests&quot;
     * fitnesseport=&quot;8082&quot;
     * resultsdir=&quot;${results.dir}&quot;
     * resultshtmlpage=&quot;fit-results.html&quot;
     * classpathref=&quot;classpath&quot; /&gt;
     * </pre
     * /
    
    
### Informações não-locais    

Garanta que o comentário que você vai escrever está perto do código que ele descreve.

### Informações excessivas

Não coloque discussões, dados históricos ou descrições irrelevantes em seus comentários.

Garanta que seu comentário é curto, direto, claro e realmente necessário.


### Conexão não óbvias

Garanta que seu comentário deixa claro o que aquele trecho de código faz.
Há comentários que não deixam claros o que o código faz, ou não está bem relacionado com o código. 


### Cabeçalhos de métodos

Métodos pequenos não precisam de muita descrição. Um bom nome para um método pequeno que faz só uma coisa é muito melhor do que usar um cabeçalho de comentário.

    /** 
     *
     * Soma
     *
     * @param num1  the num1
     * @param num2  the num2
     * @return int
     */
    public int soma(int num1, int num2) { 


### Javadocs em códigos não públicos

Os javadocs podem ser úteis para APIs públicas. Mas para códigos que não se destinam ao consumo público eles podem ser um grande problema. 

Na maioria dos casos, gerar e manter javadocs não é um trabalho fácil, além disso, não agrega valor ao cliente e raramente alguém vai ler essa documentação, em outras palavras, esse javadoc vai virar sujeira e distração.