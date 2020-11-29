## Pequenos

Métodos devem ser pequenos e de fácil entendimento. Normalmente um método deve ter quatro linhas no máximo.

## Devem fazer apenas uma coisa

Se o método é responsável por calcular um valor, ele deve fazer apenas isso, a separação de responsabilidade deve ser aplicada e levada ao pé da letra.

Exemplo:

    public double generateTotalValue(double cartValue, double discount {
           return cartValue - discount
    }