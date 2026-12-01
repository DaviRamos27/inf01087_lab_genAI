Gemini
1/12/2026
gratuito
https://share.gemini.google/zAPm4ibLxDzp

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


PROMPT AVANCADO
    Prompt:
        faca uma calculadora em C, para um programador experiente, utilize tambem a memoria para guardar resultados anteriores
    Codigo: 
        #include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <math.h>
#include <errno.h>

#define INITIAL_CAP 8
#define INPUT_BUF   256

/* Assinatura padrão para operações matemáticas */
typedef int (*math_op_fn)(double a, double b, double *out);

/* Estrutura de contexto para gerenciar o estado na Heap */
typedef struct {
    double *history;
    size_t count;
    size_t capacity;
} CalcMemory;

/* --- Operações Matemáticas --- */
static int op_add(double a, double b, double *out) { *out = a + b; return 0; }
static int op_sub(double a, double b, double *out) { *out = a - b; return 0; }
static int op_mul(double a, double b, double *out) { *out = a * b; return 0; }
static int op_pow(double a, double b, double *out) { *out = pow(a, b); return 0; }

static int op_div(double a, double b, double *out) {
    if (b == 0.0) return -1;
    *out = a / b;
    return 0;
}

static int op_mod(double a, double b, double *out) {
    if (b == 0.0) return -1;
    *out = fmod(a, b);
    return 0;
}

/* --- Gerenciamento de Memória (Heap) --- */
static int mem_init(CalcMemory *mem, size_t initial_cap) {
    mem->history = malloc(initial_cap * sizeof(double));
    if (!mem->history) return -1;
    mem->count = 0;
    mem->capacity = initial_cap;
    return 0;
}

static int mem_push(CalcMemory *mem, double val) {
    if (mem->count == mem->capacity) {
        size_t new_cap = mem->capacity * 2;
        double *tmp = realloc(mem->history, new_cap * sizeof(double));
        if (!tmp) return -1; /* Preserva o ponteiro original em caso de OOM */
        mem->history = tmp;
        mem->capacity = new_cap;
    }
    *(mem->history + mem->count) = val; /* Aritmética de ponteiros explícita */
    mem->count++;
    return 0;
}

static void mem_free(CalcMemory *mem) {
    free(mem->history);
    mem->history = NULL;
    mem->count = 0;
    mem->capacity = 0;
}

/* --- Parser de Operandos (Suporta literais, 'ans' e '$indice') --- */
static int parse_operand(const char **cursor, const CalcMemory *mem, double *out) {
    while (isspace((unsigned char)**cursor)) (*cursor)++;

    if (**cursor == '\0') return -1;

    /* Referência ao último resultado: "ans" */
    if (strncmp(*cursor, "ans", 3) == 0 && !isalnum((unsigned char)*(*cursor + 3))) {
        if (mem->count == 0) return -2; /* Memória vazia */
        *out = *(mem->history + (mem->count - 1));
        *cursor += 3;
        return 0;
    }

    /* Referência indexada à memória: "$0", "$1", ... */
    if (**cursor == '$') {
        (*cursor)++;
        char *endptr = NULL;
        errno = 0;
        unsigned long idx = strtoul(*cursor, &endptr, 10);
        if (endptr == *cursor || errno != 0 || idx >= mem->count) return -2;
        *out = *(mem->history + idx);
        *cursor = endptr;
        return 0;
    }

    /* Literal numérico padrão */
    char *endptr = NULL;
    errno = 0;
    double val = strtod(*cursor, &endptr);
    if (endptr == *cursor || errno == ERANGE) return -1;

    *out = val;
    *cursor = endptr;
    return 0;
}

int main(void) {
    CalcMemory mem;
    if (mem_init(&mem, INITIAL_CAP) != 0) {
        fprintf(stderr, "Falha fatal: sem memoria disponivel.\n");
        return EXIT_FAILURE;
    }

    /* Dispatch Table indexada diretamente pelo caractere ASCII do operador */
    math_op_fn dispatch[128] = { NULL };
    dispatch['+'] = op_add;
    dispatch['-'] = op_sub;
    dispatch['*'] = op_mul;
    dispatch['/'] = op_div;
    dispatch['%'] = op_mod;
    dispatch['^'] = op_pow;

    char line[INPUT_BUF];

    printf("Calc CLI | Operadores: + - * / %% ^ | Memoria: 'ans', '$N', 'mem', 'clear', 'quit'\n");

    while (1) {
        printf("[%zu]> ", mem.count);
        if (!fgets(line, sizeof(line), stdin)) break;

        /* Remove newline */
        line[strcspn(line, "\r\n")] = '\0';
        const char *p = line;
        while (isspace((unsigned char)*p)) p++;
        if (*p == '\0') continue;

        /* Comandos de controle */
        if (strcmp(p, "quit") == 0 || strcmp(p, "exit") == 0) break;

        if (strcmp(p, "clear") == 0) {
            mem.count = 0;
            printf("Historico limpo (capacidade mantida em %zu slots).\n", mem.capacity);
            continue;
        }

        if (strcmp(p, "mem") == 0) {
            if (mem.count == 0) {
                printf("(vazio)\n");
            } else {
                for (size_t i = 0; i < mem.count; i++) {
                    printf("  $%zu @ %p = %.10g\n", i, (void *)(mem.history + i), *(mem.history + i));
                }
            }
            continue;
        }

        /* Parsing da expressão: <operando1> <operador> <operando2> */
        double lhs = 0.0, rhs = 0.0, res = 0.0;
        int err = parse_operand(&p, &mem, &lhs);
        if (err != 0) {
            fprintf(stderr, "Erro: %s\n", err == -2 ? "Referencia de memoria invalida." : "Operando esquerdo invalido.");
            continue;
        }

        while (isspace((unsigned char)*p)) p++;
        unsigned char op_char = (unsigned char)*p;
        if (op_char >= 128 || dispatch[op_char] == NULL) {
            fprintf(stderr, "Erro: Operador '%c' nao suportado.\n", *p ? *p : '?');
            continue;
        }
        p++;

        err = parse_operand(&p, &mem, &rhs);
        if (err != 0) {
            fprintf(stderr, "Erro: %s\n", err == -2 ? "Referencia de memoria invalida." : "Operando direito invalido.");
            continue;
        }

        while (isspace((unsigned char)*p)) p++;
        if (*p != '\0') {
            fprintf(stderr, "Erro: Tokens inesperados no final da expressao: '%s'\n", p);
            continue;
        }

        /* Execução via ponteiro de função */
        if (dispatch[op_char](lhs, rhs, &res) != 0) {
            fprintf(stderr, "Erro matematico (ex: divisao por zero).\n");
            continue;
        }

        if (mem_push(&mem, res) != 0) {
            fprintf(stderr, "Erro critico: falha ao realocar memoria na Heap.\n");
            break;
        }

        printf("  $%zu = %.10g\n", mem.count - 1, res);
    }

    mem_free(&mem);
    return EXIT_SUCCESS;
}
    Explicacao:
        O codigo abordado foi bem mais complexo, utilizando funcoes mais elaboradas, alocacao dinamica de memoria e ponteiros, a legibilidade diminuiu consideravelmente, visto que a complexidade do codigo aumentou, o parte do prompt "para programadores experientes" auxiliou para essa construcao
    Analise Critica:
        A legibilidade diminuiu consideravelmente e a complexidade e dificuldade de compreensao do codigo tambem

    
