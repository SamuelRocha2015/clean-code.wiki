# Testes

## T1 - Testes insuficientes
Quantos testes devo escrever para um método? Alguns programadores vão dizer simplesmente "acho que é suficiente". Outros, ainda piores, vão testar apenas o "caminho feliz". Uma coleção de testes deve testar tudo o que pode vir a falhar. Os testes são insuficientes enquanto houver condições que não tenham sido exploradas pelos testes ou cálculos que não tenham sido validados. 

## T2 - Use ferramentas de cobertura
Essas ferramentas são bastante úteis, pois informam lacunas, brechas no seu código que ainda não foram exploradas e podem haver BUGs escondidos ali. Em geral, a ferramenta vai marcar de verde as linhas cobertas pelo seu teste e de vermelho as não cobertas, facilitando a criação de novos testes.

## T3 - Nao pule testes triviais
São fáceis de criar e geram grande valor de documentação, além de que métodos que hoje são bem simples amanhã podem evoluir e com os testes você vai garantir que tudo evoluiu sem quebrar nada.

## T4 - Um teste ignorado é uma questão sobre ambiguidade
Às vezes, um requisito não está claro para nós e o que fazemos? ignoramos o teste. Mas, se você ignorar um teste logo outros também serão ignorados e sua suíte de testes estará desatualizada mais rápido do que você imagina.

## T5 - Testes condições de limites
Sempre crie testes para condições de limites, às vezes entendemos a parte central de um código mas erramos sobre seus limites. Ver G3.

## T6 - Teste abundantemente Bugs próximos
Bugs tendem a se reunir, quando encontrar bugs em em uma parte da aplicação, você deve explorar essa parte, pois é bem provável que existam outros bugs escondido ali.

## T7 - Padrões de falhas são reveladores
Às vezes é possível encontrar bugs apenas pelo padrão de falhas que são apresentados.  "Todas as entradas maior ou igual a 10 falharam", ou ainda "Todas os testes com valores negativos falharam", etc. Até mesmo o relatório de cobertura pode te mostrar um problema no seu código. 

## T8 - Padrões de cobertura de testes podem ser reveladores
Analisar os trechos que estão ou não cobertos pelos testes podem te ajudar a criar novos testes ou mesmo a encontrar bugs (às vezes uma lista está sempre vazia, ou você criou um if que nunca atende à condição...)

## T9 - Testes devem ser rápidos
Um teste lento é um teste que será abandonado quando as coisas começarem a apertar. Garanta sempre que seus testes são executados de forma rápida e eficiente. Lembre-se um teste unitário deve seguir o princípio F.I.R.S.T. 

## T10X - Código de teste também é código
Trate os códigos dos testes da mesma forma que trata os códigos de produção. 

Não adianta criar testes se vai criar de qualquer jeito, se sua equipe não se preocupa com a qualidade dos códigos de teste, eventualmente os códigos vão virar uma loucura e vai ser mais difícil escrever os testes que o código de produção e por fim sua equipe vai acabar abandonando os testes. 

Adote os mesmos padrões de qualidade para os testes, use frameworks como hamcrest e AssertJ que podem te ajudar na escrita dos testes...

