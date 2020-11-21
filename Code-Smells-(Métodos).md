# Métodos

## M1 - Parâmetros em excesso
Os métodos devem ter um número pequeno de parâmetros, o ideal é:
* Inicialmente, nenhum parâmetro 
* Depois apenas 01 parâmetro
* Depois 02 parâmetros
* Por fim, mas com cautela, 03 parâmetros

Mais que 03 parâmetros é questionável. Se um método recebe mais que 03 parâmetros para sua execução, talvez, seja mais interessante ele receber um objeto, além de que, se ele recebe tantos parâmetros assim, provavelmente ele está fazendo mais de uma coisa... 

Já vi métodos com 08 parâmetros e com isso o programador tem que decorar cada um deles enquanto lê o código. Outro problema é a manutenabilidade, onde tem 08 pode ter 09 ou 10... 

## M2 - Parâmetros de saída
Parâmetros de saída são inesperados e confundem a mente do leitor, o programador espera que o parâmetro seja de entrada e não de saída. 

[EXPLICAR PARAMETROS DE SAIDA]

## M3 - Parâmetros lógicos
Parâmetros booleanos entregam de cara que seu método faz mais de uma coisa, já começou errado... 

Já me deparei com métodos que tinham vários parâmetros booleanos e consequentemente uma série de validações usado operadores lógicos (&& e ||). Se você está usando parâmetros lógicos, é sinal que seu método precisa ser refatorado.

Outro problema é a quantidade de bugs que costumam ser gerados em métodos que possuem parâmetros lógicos.  

Veja o exemplo a seguir:

Ver F1. 

## M4 - Métodos mortos
Às vezes removemos chamadas a métodos, mas o método continua lá, morto, sem ser usado por mais nenhuma outra parte do código. Esses métodos tendem a ficar lá por bastante tempo, apenas acumulando lixo e muitas vezes eles chamam outros métodos que também não são chamados por mais ninguém. Ver C5.
