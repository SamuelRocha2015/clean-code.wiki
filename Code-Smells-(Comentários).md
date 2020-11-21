# Comentários

## C1 - Informações inapropriadas
Exemplos de informações inapropriadas são número da demanda, autor, data da última atualização, históricos…  Meta dados não devem ficar no seu código fonte. 

Você provavelmente tem um sistema de controle de versão e um sistema de controle de demandas, então cada informação deve estar no seu devido lugar e não amontoadas no seu código. 

## C2 - Comentários obsoletos
O código é atualizado constantemente porém sempre esquecemos de atualizar seus respectivos comentários. Um comentário desatualizado é um comentário obsoleto.  Muitas vezes esses comentários obsoletos vão mais atrapalhar que ajudar. Sempre que encontrar um comentário assim atualize-o ou remova-o. 

## C3 - Comentários redundantes
Comentários redundantes são aqueles que descrevem algo que já esta auto-explicativo, por exemplo:  


Outro exemplo de comentários redundantes são os javadocs, eles falam o que está escrito na assinatura do método… Observe que no exemplo a seguir há mais comentários do que código e que os comentários não são tão relevante:


OBS: Se você estiver criando uma API pública talvez faça sentido o uso de javadocs. 

## C4 - Comentários mal escritos
Se vai escrever um comentário, então que seja bem escrito. Ja vi comentarios que continham apenas palavras-chaves, como se fossem tags separadas por “,”, mas o que isso realmente significava? Só o autor sabia… Outros comentários obscuros que falavam muitas coisas mas não diziam nada.  

Se vai investir tempo escrevendo um comentário, garanta que você está sendo claro, direto, objetivo, não está cometendo erros gramaticais ou de ortografia, cuidado com a pontuação, selecione bem suas palavras, não diga o óbvio, não erre, seja breve. 

## C5 - Código como comentários 
Na minha opinião esse é um dos piores…Trechos de código comentados. Quem sabe se aquilo é importante ou não? Quem sabe por que eles ainda permanecem ali? Cada dia eles ficam mais e mais desatualizados, chamando métodos que não existem mais, referenciando variáveis que não existem mais, fazendo coisas que já mudaram há muito tempo... 

Sempre que achar um trechos de código comentado, apague-o! Você tem um sistema de controle de versão, se alguém precisar deste trecho pode consultá-lo na versão anterior. 

## C6X - Quantidade de comentários (tamanho dos comentários) 
Esta regra não está citada na lista de Uncle Bob, mas já me deparei várias vezes com este problema, então resolvi citá-lo aqui.

Já vi componentes onde para cada linha de código havia uma linha de comentário acima. Isso atrapalha a leitura, além de que, seu código está tão ruim assim? Se a resposta for sim, então reescreva seu código, não crie uma linha de comentário para cada linha de código! 

Um outro exemplo, é quando temos um comentário de 5 ou 7 linhas, resuma a sua ideia, seja objetivo. Ver C4.
