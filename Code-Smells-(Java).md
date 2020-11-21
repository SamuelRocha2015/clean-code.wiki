# Java

## J1 - Evite longas listas de importação usando wildcards
Se você tem duas ou mais classes de um mesmo pacote, então importe o pacote todo usando o *. 

Você não vai ter problemas de otimização e de performance se você fizer a importação usando o *. Por outro lado, uma classe com uma lista excessiva de imports pode ser simplificada e diminuir a quantidade de linhas usadas.  

## J2 - Não herde as constantes
Alguns programadores, para facilitar a vida, colocam constantes no topo da hierarquia, em interfaces ou em classes bases e com isso todas as outras classes vão ganhar estas constantes. Mas será que elas realmente deveriam estar lá? 

## J3 - Constantes versus Enums
Às vezes insistimos em usar constantes onde poderíamos usar Enums. Enums são classes Java, podem ter métodos e atributos permitindo muito mais expressividade e flexibilidade. 
