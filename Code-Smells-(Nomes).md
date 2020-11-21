# Nomes

## N1- Nomes descritivos
Não se apresse ao escolher os nomes, garanta que eles sejam descritivos, use a regra da menor surpresa. 

Lembre-se que o código muda, então evolua o nome das suas variáveis, classes, métodos, etc.A medida que seu código evolui. Os nomes são responsáveis por 90% da legibilidade do código, você precisa tomar tempo para escolhê-los e mantê-los relevantes.

## N2- Escolha nomes no nível certo de abstração
Não escolha nomes que indiquem a implementação, mas nomes que reflitam o nível de abstração no qual você está trabalhando. 

## N3- Use nomenclatura padrão onde for possível
Sempre que possível use uma nomenclatura padrão no seu projeto, 


**OBS:** Cuidado para não exagerar nas nomenclaturas, seja relevante, não crie padrões exagerados e desnecessários. Converse com o seu time sobre os padrões adotados, todos devem concordar (minimamente), seguir e garantir que os demais também estão seguindo. 

## N4- Nomes não ambíguos
Cuidado para não usar um nome ambíguo dando margem para o leitor entender de um jeito ou de outro.

## N5- Nomes longos para escopos grandes
Use nomes maiores em escopos maiores (de modo proporcional), isso vai facilitar o seu leitor quando ele precisar pesquisar em um determinado escopo. 

Imagine pesquisar em projeto grande uma classe que se chama PCont. O que é PCont? 
Agora imagine, no mesmo escopo, pesquisar a classe ProductCont, já melhorou um pouco.

## N6- Evite codificações
Hoje em dia não é mais considerada uma boa prática usar codificações sobre escopo, tipo de variável ou projeto... Prefixos como m_ ou f sao inúteis, usar a sigla do projeto no começo dos nomes das classes como AM_UserController para o sistema Account Manager. Esses recursos são inúteis e distrativos podem mais atrapalhar do que ajudar. Não precisamos mais disso, pois dispomos de recursos poderosos nas nossas IDEs.

## N7- Nomes devem descrever efeitos colaterais
O nome deve descrever tudo o que uma função/método/classe é ou faz, o seu leitor não deve ter surpresas com o nome que você escolheu para o seu módulo. Se você seguiu as demais práticas, vai ser mais simples escolher um nome que traduza tudo o que seu módulo faz. 

## N8X - Use uma linguagem única
Um dos conceitos mais importantes do DDD (Domain Driven Design) e que procuro sempre trazer para as equipes que participo, é o conceito de Linguagem Ubíqua. É extremamente importante ter a mesma linguagem do cliente, a mesma linguagem do domínio da sua aplicação. Nomeie seus métodos e classes usando a mesma terminologia do seu cliente (obviamente, sempre respeitando os níveis de abstração do seu projeto). 

Outro ponto importante, é usar os mesmo termos em equipes diferentes, se você vai modelar um atributo no seu back-end use o mesmo nome que o front-end vai usar e o mesmo usado pela equipe de qualidade e que no final deve ser o mesmo termo usado pelo cliente e pelo PO do projeto. Isso gera menos confusão e ajuda na manutenção. Já participei de um projeto onde o cliente chamava um atributo de preferência, o back-end de tag, o front-end de categoria e a equipe de qualidade de seção. Imagina a loucura que era conversar entre os times... 

## N9X -  Utilize o nome da solução 
Digamos que você usou um design pattern na sua solução ou mesmo um algoritmo famoso, nomeie suas classes explicitando o padrão usado. Por exemplo se você cria um builder para a classe Product, é uma boa idéia chamar sua classe de ProductBuilder, isso vai facilitar, caso o programador que vai trabalhar na sua solução não esteja familiarizado com o builder.
