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
         int leftLimit = 97; // letter 'a'
         int rightLimit = 122; // letter 'z'
         int targetStringLength = 10;
         return generateRandomAlphabeticText(leftLimit, rightLimit, targetStringLength);
    }
    
    public String generateRandomAlphabeticText(int leftLimit, int rightLimit, int targetStringLength) {
       Random random = new Random();
       return random.ints(leftLimit, rightLimit + 1).limit(targetStringLength).collect(StringBuilder::new, 
              StringBuilder::appendCodePoint, StringBuilder::append).toString();
    }

