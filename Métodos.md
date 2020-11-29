## Pequenos

Métodos devem ser pequenos e de fácil entendimento. Normalmente um método deve ter quatro linhas no máximo.

## Devem fazer apenas uma coisa

Se o método é responsável por calcular um valor, ele deve fazer apenas isso, a separação de responsabilidade deve ser aplicada e levada ao pé da letra.

public double generateTotalValue(double cartValue, double discount) {
       return cartValue - discount;
}

Exemplo:

    //Verifica se o usuário tem todos os acessos
    if(user.flags.equals(ACCESS_FLAG) &&  user.isActive)

ou isso: