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