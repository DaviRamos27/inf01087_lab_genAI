Gemini
1/12/2026
gratuito
https://share.gemini.google/GS5uuhMcupGT

2.
    A diferenca principal esta na precisao das informacoes, visto que um prompt escasso de informacoes e fraco conceitualmente gera uma resposta sem detalhamento de certos conceitos, ja um prompt mais elaborado gera uma resposta mais completa, que abrange de maneira mais substancial cada topico.

3
    Prompt: faca um codigo para uma calculadora
    Codigo:#include <stdio.h>

// Funções que recebem os operandos por valor e o ponteiro para onde guardar o resultado
void somar(float a, float b, float *resultado) {
    *resultado = a + b;
}

void subtrair(float a, float b, float *resultado) {
    *resultado = a - b;
}

void multiplicar(float a, float b, float *resultado) {
    *resultado = a * b;
}

// Retorna 1 (sucesso) ou 0 (erro de divisão por zero)
int dividir(float a, float b, float *resultado) {
    if (b == 0) {
        return 0; 
    }
    *resultado = a / b;
    return 1;
}

int main() {
    float num1, num2, resultado = 0.0;
    char operador;
    int operacao_valida = 1;

    printf("=== Calculadora em C ===\n");
    printf("Digite a expressao (ex: 10 + 5): ");
    scanf("%f %c %f", &num1, &operador, &num2);

    // O operador '&' envia o endereço de memória da variável 'resultado'
    switch (operador) {
        case '+':
            somar(num1, num2, &resultado);
            break;
        case '-':
            subtrair(num1, num2, &resultado);
            break;
        case '*':
            multiplicar(num1, num2, &resultado);
            break;
        case '/':
            operacao_valida = dividir(num1, num2, &resultado);
            if (!operacao_valida) {
                printf("Erro: Divisao por zero nao e permitida.\n");
            }
            break;
        default:
            printf("Erro: Operador '%c' invalido.\n", operador);
            operacao_valida = 0;
    }

    if (operacao_valida) {
        printf("Resultado: %.2f\n", resultado);
    }

    return 0;
}
    Explicacao: o codigo abordado utilizou funcoes para aplicar as operacoes da calculadora, tratando o operador como um char e usando o operador digitado pelo usuario como um guia para qual funcao utilizar
    Analise Critica:
        o codigo abordado foi simples, a ia guardou a informacao de utilizar ponteiros em C e ja aplicou essa linguagem.


    
