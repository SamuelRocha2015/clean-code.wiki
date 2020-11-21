# Geral

## G1 - Múltiplas linguagens em um único arquivo fonte
Nada mais confuso ou desleixado que ter um arquivo fonte contendo várias linguagens diferentes, um bom exemplo é uma arquivo HTML com código CSS, Javascript, Java, comentários em português, etc. Uma verdadeira confusão.

O problema aqui não é usar várias linguagens, mas, jogar todas elas em um único arquivo, mantenha um padrão no seu projeto, separe as linguagens nos seus respectivos arquivos-fonte. 

## G2 - Comportamento óbvio não é implementado
Sempre programe seguindo o princípio da menor surpresa, ou seja, quem vai ler o seu código deve ter a menor surpresa possível (ou nenhuma surpresa). Seu código deve implementar o que o leitor espera.


O que faz o método acima? Ou o que o método acima deveria fazer?

Quando o comportamento esperado não é implementado, os outros desenvolvedores não podem mais confiar em você e precisam entrar nos seus métodos para verificar o que eles realmente fazem, isso fere os princípios da OO, atrapalha o projeto e deixa o código confuso e de difícil manutenção. 

## G3 - Comportamento incorreto nos limites

[VALIDAR VERSAO ORIGINAL]

Quantas vezes você tinha certeza que aquele if estava certo, mas… Supresa! Um bug bem ali, no limite da condição! Faltava um sinal de = pois a condição era >= e não apenas >. 
Muitas vezes criamos nossas condições de limites e negligenciamos na hora dos testes, por ser “só uma condição simples”.  Cada condição de limite deve ser devidamente testada, vejamos um simples exemplo:

Se você verifica se o usuário é maior de idade, você deveria ter no mínimo 03 cenários de testes: 
* Usuário com 17 anos
* Usuário com 18 anos
* Usuário com 19 anos

É comum testarmos se ele tem menos que 18 ou mais que 18 e esquecermos do teste quando ele tem 18. Isso é uma condição de limite e é comum os bugs se esconderem nesse ponto do código. 

Você pode ir até mais além, o que seu código faz se o usuário tem 17 anos e 11 meses? Mas isso já é um outro tema...

## G4 - Seguranças anuladas
Deixar de criar um testes por que uma funcionalidade/método é muito simples, desativar os avisos da IDE, não executar a ferramenta de análise de código, não fazer o code review, pular a fase de testes simplesmente porque não vai dar tempo… 
Esses são exemplos comuns no nosso dia a dia de segurança anulada. E o que ganhamos? Uma entrega cheia de bugs, uma entrega sem sucesso, o cliente/PO insatisfeitos com a entrega e consequentemente a perda de moral do time. 
Lembre-se é seu dever como desenvolvedor cuidar do código! 

## G5 - Duplicação
Com certeza este é um dos problemas mais falados e incrivelmente um dos mais comuns na programação OO. Código duplicados podem levar ao caos na correção de bugs ou na mudança de requisitos, pois você nunca tem certeza se todos os lugares foram alterados. Uso a seguinte regra: “se você precisa fazer a mesma alteração em mais de um lugar, parabéns, seu código está duplicado”.

Você tem duplicação de código em:
* Trechos exatamente iguais (ctrl + c e ctrl + v)
* Trechos parecidos  (ctrl + c e ctrl + v, mas com pequenas alterações)
* Trechos diferentes mas que fazem a mesma coisa
	
Sempre que achar código duplicado em seu projeto, elimine-o!

## G6 - Código em nível errado de abstração
Criamos abstrações e separamos comportamentos mais genéricos de comportamentos mais especialistas, isso é bom e importante, mas às vezes, por preguiça, falta de tempo ou falta de conhecimento, colocamos conceitos específicos em classes básicas e com isso todas as classes da hierarquia vão passar a enxergar esses conceitos e assim abrimos a porta para entrada dos bugs e geramos trabalho de manutenção para nós mesmos. 

Um bom exemplo, são aqueles métodos com @Override mas sem implementação, simplesmente retorna vazio, null, ou 0, sem implementação nenhuma. Será que esses métodos deveriam estar mesmo na classe base? No futuro, esses métodos podem nos trazer dores de cabeça.



Reflita se o comportamento realmente está no nível certo de abstração. Ver G7.

## G7 - As classes bases dependem de suas derivadas
Outro problema comum encontrado em classes bases, são quando elas fazem referência às suas derivadas. Existem algumas exceções, mas de modo geral, uma classe base não deveria referenciar uma derivada. Ver G6.

## G8 - Informações excessivas
Módulos bem definidos costumam ter interfaces pequenas que costumam fazer muito pouco, com isso seu código fica sempre coeso e com baixo acoplamento. 

Quanto menos métodos tiver uma classe, melhor. Quanto menos variáveis um método usar, melhor. Quanto menos variáveis tiver uma classe, melhor. 

## G9 - Código morto
Código morto é aquele que não é mais executado, muitas vezes ele acaba ficando escondido em uma classe Util, uma condição if que nunca vai ser executada, um try-catch que nunca ocorre, etc. 

O problema do código morto é que quanto mais se passa o tempo mais ele “cheira mal”, pois este código vai conter regras antigas, padrões que não são mais usados e ainda pior, às vezes fazemos manutenção no código morto para ele continuar compilando no projeto, mas não o removemos.

## G10 - Separação vertical
Acho esta regra bastante interessante, comecei a aplicá-la no dia a dia e facilita bastante a leitura do código.

A regra consiste em deixar as “coisas perto”:
* Deve-se declarar variáveis próximas de onde são usados
* Deve-se declarar métodos próximos de onde são usados
* Deve-se declarar variáveis locais diretamente acima do seu primeiro uso
* Um método privado deve ficar diretamente abaixo do seu primeiro uso

Seguindo essas regras, o seu leitor tem mais facilidade para entender seu código, pois as “coisas perto”, ele só precisa olhar um pouco para baixo ou para cima e tudo estará lá. 
	
## G11 - Inconsistencia
Se você faz uma coisa siga sempre o mesmo padrão. 

Observe os seguintes métodos:

O que eles têm em comum? Eles criam alguma coisa, mas se todos eles criam alguma coisa, por que em cada parte do código aparece um nome diferente para a função de criar?

Mais uma vez voltamos ao princípio da surpresa mínima, o leitor precisa ficar decorando os vários padrões que você tem no código para fazer a mesma coisa, isso é ruim. Estipule e siga sempre os mesmos padrões. 

## G12 - Entulho
Construtores, métodos e variáveis não utilizados, comentários irrelevantes, etc. Tudo isso são entulhos, livre-se de tudo isso, mantenha seus arquivos-fonte sempre limpos e organizados.

## G13 - Acoplamento artificial
Coisas que não dependem uma da outra devem ficar desacopladas, por exemplo, você cria um Enum genérico dentro de uma classe específica, então todos os lugares que usarem o seu Enum genérico vão precisar chamar a classe específica. O mesmo ocorre em funções estáticas declaradas em classes específicas e também com constantes. Pense bem antes de sair jogando as coisas por aí…

Observe o exemplo a seguir, a classe Address foi modelada dentro da classe User:


E agora quem usa Address precisa de User:


## G14 - Feature Envy
Os métodos de uma classe deveriam ficar interessados nas variáveis e métodos desta mesma classe e não nas de outras classes. Quando nosso método usa métodos de acesso e modificação de algum outro objeto para manipular os dados dentro deste objeto, nosso método está invejando o escopo da classe do objeto, ele não queria estar ali, ele queria estar dentro da classe do objeto.

Observe o simples exemplo a seguir:

O método calculateArea está interessado nas informações da classe Rectangle, ele está invejando o escopo de outra classe. O coerente é a classe Rectangle fornecer as informações necessárias.  Se no futuro esse cálculo mudar, quem deve se ocupar desta mudança é a classe Rectangle e não quem a utiliza. 




## G15 - Parâmetros Seletores
Ver M3.

## G16 - Propósito obscuro
Nosso código deve ser o mais claro, expressivo e objetivo possível, mas alguns trechos são obscuros, são de difícil leitura. Uso de números mágicos, expressões contínuas, notação húngara, abreviações atípicas, etc. Tudo isso são recursos que tornam nosso código obscuro. 

Observe o método a seguir, o que ele faz? qual seu propósito?


Este exemplo usa tudo o que um programador não deveria usar no seu dia a dia números mágicos, abreviações atípicas, expressões contínuas, etc. Apesar do método de ser obscuro, trata-se de um simples cálculo de IMC. 


## G17 - Responsabilidade mal intencionada
Onde colocar o código, é uma das questões mais importantes no desenvolvimento, por exemplo, onde você colocaria a constante PI? Na classe Math? Ou talvez na classe Trigonometry ou na classe Circle? Ou será melhor em Constants ou em MathUtil?

Mais uma vez voltamos ao princípio da menor surpresa, coloque o código onde o seu leitor espera que esteja, no caso de PI deve ficar no mesmo lugar onde estão os métodos de trigonometria. 

Para ajudar a tomar esta decisão:
* Use um bom nome para seu método, variável, constante… 
* Pense em que parte da aplicação este trecho está sendo usado? 
* Se você vai colocar seu trecho na classe A, veja o que tem nesta classe e quem a utiliza, faz realmente sentido colocar na classe A?

## G18 - Modo estático inadequado
Métodos estáticos são ótimos, porém, às vezes, exageramos e criamos métodos estáticos desnecessários, criamos métodos estáticos semelhantes para objetos semelhantes, talvez fosse melhor usar o polimorfismo ao nosso favor, me vez de criar vários métodos estáticos.

## G19 - Use variáveis descritivas
Kent Beck escreveu sobre isso nos seus smalltalk best practice patterns e implementation patterns. Uma forma muito eficiente de deixar seu código legível é separar os cálculos em valores intermediários, armazenados em variáveis com nomes descritivos.  

Se você joga o cálculo no seu código, cheio de expressões, letras e números perdidos, seu leitor vai demorar um pouco mais para entender, faça o calculo por etapas com bons nomes de variáveis. 

## G20 - Nomes de funções devem dizer o que elas fazem
Essa regra está dentro do princípio da menor surpresa. Quantas vezes você viu um método que seu nome dizia uma coisa mas ele fazia outra? 

Se você precisa ler a implementação para saber o que um método faz, então você precisa escolher outro nome ou reorganizar a funcionalidade. 

## G21 - Entenda o algoritmo
Muitas vezes fazemos o código funcionar, está rodando, está passando nos casos de testes, está ótimo. Mas essa não deveria ser a realidade, pois é aí que começamos a inserir bugs. 

Se você trabalha em trecho/algoritmo que você ainda não entendeu todas as suas partes 100%, corre um grande risco de você inserir validações erradas, criar coisas desnecessárias...

Entenda bem o código que está trabalhando, refatore o código para ficar cada vez mais claro, com isso você vai ter mais segurança e certeza no que está mexendo. 

## G22 - Torne dependências lógicas em dependências físicas
Isso acontece quando você pede uma informação a outro módulo, porém passando dependências lógicas para que o módulo consiga atender sua solicitação. vejamos um exemplo:

Se o módulo vai retornar o valor em Real ele deveria saber o valor da cotação, quem chama, simplesmente quer a conversão, ora, se eu digo a cotação e o valor por que eu preciso de outro módulo? Essa dependência lógica deve ser transformada em física, ou seja, o módulo conversor deve saber a cotação do dia. 

## G23 - Prefira polimorfismo a if...else/switch...case
O switch para ser uma boa solução, mas é sempre bom reavaliar essa solução, será mesmo que preciso de um switch? Ou será que posso usar o polimorfo? A maioria das pessoas usa o switch por ser a solução por força bruta óbvia. 

## G24 - Siga as convenções e padrões
Todas as equipes devem ser padrões, não precisar criar um documento .pdf com todos os padrões (já trabalhei em lugares que havia um enorme documento com todos os padrões, mas interessantemente na prática o documento não era seguido) . O seu código pode ser seu documento de padrões. 

É importante seguir regras como por exemplo, como nomear, estruturas, tratamento de erros, etc. Todos os membros devem ser as convenções. Cada um ter suas próprias convenções, só atrapalha o time e o código vira uma salada.

## G25 - Substitua os números mágicos
Números aleatórios e jogados no meio do código geralmente causam bastante confusão, esses são os famosos números mágicos, que estão lá confundindo o seu leitor.
O que é o número 86.400 no meio do código? Difícil adivinhar? Mas e se este número estivesse dentro da constante SECONDS_PER_DAY? Viu como ajuda?
Não deixe os números jogados no meio do código, sempre os encapsule (claro, sempre existem exceções).

Além dos números, guardar as cadeias de caracteres também ajuda bastante, principalmente durante a manutenção.  

## G26 - Seja preciso
Tome decisões certo de que são as melhores. Seu método vai mesmo retornar uma ArrayList, não é melhor retornar List? Vai retornar null para quem chama seu módulo? É realmente necessário criar este método set? Esse método precisa realmente ser público? 

Não faça “apenas rodar”, pense em quem vai usar o seu módulo, pensa no amanhã, escreva de forma eficaz, não dê brechas para “bugs bestas”, não seja desleixado. 

## G27 - Estruturas acima de convenções
Com certeza as convenções são importantes no processo de desenvolvimento (e acredito que toda equipe deva ter as suas).

Mas sabe aquela funcionalidade de última hora? Ou aquele bug que só falta ele pra disponibilizar a aplicação? Ou aquele pequeno ajuste na sexta-feira final da tarde? Pronto é aí que as estruturas vão realmente vai garantir a qualidade do código.

Se seu código está bem estruturado, se as interfaces e classes abstratas estão no lugar certo, se os design patterns estão bem empregados na sua arquitetura, o programador não vai ter como fugir disso, ele não vai ter como quebrar. 

## G28 - Encapsule as condicionais
Estruturas condicionais já são complexas, ainda mais se estiverem aninhadas, com vários AND e OR, vários parênteses e tudo isso dentro de uma estrutura if/while… Com certeza seu leitor vai precisar analisar mais de uma vez para entender as condições.

Jogue as condições dentro de um método booleano, seu código vai ficar expressivo, menor, claro e objetivo, quem vai ler vai ter mais facilidade para entender e encontrar bugs. 

## G29 - Evite condicionais negativas
Há estudos que indicam que o cérebro humano tem um pouco mais de dificuldade para entender condições negativas, então sempre que possível, use condicionais afirmativas

## G30 - As funções devem fazer só uma coisa
É tentador criar funções que fazem mais de uma coisa, com várias seções. Essas funções devem ser divididas em outras melhores, cada uma fazendo apenas uma coisa e com um bom nome, dessa forma você:
* Facilita a leitura
* Facilita a criação de testes
* Facilita a manutenção 
* Facilita a bugs
* Etc.

## G31 - Acoplamento temporários ocultos
às vezes precisamos criar acoplamentos temporários, mas não devemos ocultá-los, devemos deixá-los claro. 

Imagine o exemplo, em que você precisa primeiro salvar no banco, após notificar um sistema de parceiro e por fim enviar um e-mail e por um motivo de seu negócio, sempre deve ser nesta ordem, isso é um acoplamento temporário. 

Quando você precisar deste acoplamento, crie recursos para que todos sigam a mesma regra, senão outro programador desavisado ou apressado pode inverter a sequência. Vejamos um exemplo.

O que proíbe um desenvolvedor inverter a sequência? Nada, ou seja, o acoplamento está oculto, você precisa avisar que existe uma ordem a seguir. Vejamos uma possível solução:


Isso expõe o acoplamento temporário, cada função vai fornecer um resultado que será usado pela próxima. Isso aumenta a complexidade dos seus métodos, mas por outro lado você expõe o seu acoplamento.

## G32 - Não seja arbitrário
Tenha uma razão para estruturar o seu código e certifique-se de ser claro por que estruturar o seu código desta forma, se você estruturar o código de forma arbitrária, outras pessoas irão fazer mais códigos arbitrários. Mas se uma estrutura parece consistente em todo o código, as pessoas irão usá-la e preservar a convenção usada. 

## G33 - Encapsule as condições de limite
Condições de limites são difíceis de acompanhar, as encapsule em um único lugar. Veja o exemplo a seguir:


Observe que level + 1 aparece duas vezes (inclusive no if), isso é uma condição de limite deveria estar encapsulada em algo como nextLevel.



## G34 - Funções devem descer apenas um nível de indentação
Essa é uma regra bem simples de entender, mas bem difícil de seguir. Idealmente, os seus métodos deveriam ter apenas um nível de indentação (tab), se ele tem mais de um nível, provavelmente tem trechos que estão dentro de um bloco if/while/etc. O que leva a crer que ele está fazendo mais de uma coisa. Lembre-se um método só deve fazer uma única coisa. É uma boa idéia extrair os trechos dentro de blocos if/while/etc. para outros métodos.

## G35 - Mantenha os dados configuráveis em níveis altos
Se você tem uma constante com valor padrão ou de configuração esperado em alto nível de abstração, não a jogue em um nível baixo de abstração, deixa-a exposta, onde é esperada. 

## G36 - Evite navegação transitiva
De modo geral, não queremos que um módulo saiba muito sobre os seus colaboradores, por exemplo, se A colabora com B e B com C, não queremos que A enxergue C: 


Isso se chama Lei de Demeter. Devemos garantir que uma classe só enxergue seus colaboradores imediatos e não toda a cadeia de relacionamentos. Desta forma se um colaborador muda você não quebra toda a cadeia. 

## G37X - Use ferramentas de Análise de código
Esta é uma dica que tenho trazido para as minhas equipes. É sempre bom ter uma ferramenta de análise estática de código, uma ferramenta que vai analisar código morto, comentado, duplicado, complexo, normas de codificação, etc.

Mas atenção, a ferramenta não substitui o code review, ela ajuda, pois com ela, seu code review vai ser feito em "alto nível", muito mais direto. 

Sempre que possível, uso o sonarqube para o projeto (em um ambiente de DEV/TESTES - com o objetivo de deixar a informação pública e transparente) e o plugin para IDE do sonar lint (no ambiente local de cada desenvolvedor - para ser usado durante o processo de desenvolvimento). 
