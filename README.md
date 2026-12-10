# Algoritmos e Lógica de Programação II (ALP-II)

Repositório com atividades práticas desenvolvidas em **Linguagem C** para a disciplina de **Algoritmos e Lógica de Programação II**, do curso de Bacharelado em Ciência da Computação do **IFSP Presidente Epitácio**.

![Language](https://img.shields.io/badge/Language-C-00599C?logo=c&logoColor=white)
![Disciplina](https://img.shields.io/badge/Disciplina-ALP%20II-2ea44f)

## Estrutura do Repositório

| Pasta | Arquivos | Conteúdo |
| :--- | :--- | :--- |
| `Atividade 1 - Cadeia de Caracteres/` | `caracter ex1.c`, `caracter ex2.c`, `fixacao ex1.c`, `fixacao ex2.c`, `paralelos ex1.c` | Exercícios de manipulação, percorrimento e tratamento de *strings* e vetores paralelos em C. |
| `Atividade 2 - Registros e Tabelas/` | `principal.c`, `tabelaProdutos.h`, `tabelaVendas.h` | Sistema modularizado em C com `struct` e cabeçalhos (`.h`) para controle de produtos e vendas em tabelas. |
| `Atividade 3 - Arquivos de texto/` | `pt1/` (exerc1, exerc2, exerc3, exerc4), `pt2/` (exerc1, exerc4) | Leitura, escrita e persistência de dados em arquivos de texto (`.txt`) com `FILE*` em C. |

## Tecnologias Utilizadas

- **Linguagem C** (bibliotecas padrão como `stdio.h`, `stdlib.h`, `string.h`)
- Modularização com arquivos de cabeçalho (`.h`) e manipulação de arquivos texto

## Como Compilar e Executar

```bash
git clone https://github.com/martellileo/ALP-II.git
cd ALP-II
```

Compile qualquer exercício com `gcc`:

```bash
gcc "Atividade 1 - Cadeia de Caracteres/caracter ex1.c" -o programa
./programa
```

Para a **Atividade 2**:

```bash
cd "Atividade 2 - Registros e Tabelas"
gcc principal.c -o principal
./principal
```
