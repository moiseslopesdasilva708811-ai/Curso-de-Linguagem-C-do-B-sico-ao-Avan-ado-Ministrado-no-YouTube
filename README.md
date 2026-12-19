# Programação Avançada - Curso Ministrado no YouTube

\<p align="center">   \*\*Estudos, exercícios e implementações em Linguagem C\*\* \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c](https://img.shields.io/badge/Language-C-blue?style=for-the-badge\&logo=c)" alt="C">   \<img src="[https://img.shields.io/badge/Universidade-UFRN-orange?style=for-the-badge](https://img.shields.io/badge/Universidade-UFRN-orange?style=for-the-badge)">   \<img src="[https://img.shields.io/badge/Período-2026.2-green?style=for-the-badge](https://img.shields.io/badge/Período-2026.2-green?style=for-the-badge)">   \<img src="[https://img.shields.io/badge/Disciplina-BEC1121-purple?style=for-the-badge](https://img.shields.io/badge/Disciplina-BEC1121-purple?style=for-the-badge)"> \</p>

## Sobre a disciplina

Este repositório reúne materiais de estudo, exercícios práticos, algoritmos e implementações desenvolvidos durante a disciplina **Algoritmos e Estruturas de Dados I (BEC1121)**, do curso de Engenharia de Computação da Universidade Federal do Rio Grande do Norte (UFRN).

A disciplina aborda os fundamentos da programação em C, desde conceitos básicos de compilação, tipos de dados e operações até tópicos mais avançados, como ponteiros, alocação dinâmica, estruturas de dados, gerenciamento de memória, depuração e desenvolvimento de código seguro.

O objetivo é desenvolver uma base sólida em programação estruturada, compreensão do funcionamento interno dos programas e aplicação de técnicas fundamentais para a construção de software eficiente e organizado.

## Conteúdo programático

### Unidade I — Fundamentos da Linguagem C

**Período:** 11/08/2026 – 16/09/2026

- Linguagem C.
- Compilação e interpretação.
- Entrada e saída de dados.
- Operações aritméticas.
- Operações bit a bit (Bitwise).
- Tipos de dados.

**Exercícios práticos — Beecrowd**

| Problema | Descrição                                                                 |
| -------- | ------------------------------------------------------------------------- |
| 1193     | [Conversão entre Bases](https://judge.beecrowd.com/pt/problems/view/1193) |
| 1138     | [Contagem de Dígitos](https://judge.beecrowd.com/pt/problems/view/1138)   |
| 1212     | [Aritmética Primária](https://judge.beecrowd.com/pt/problems/view/1212)   |
| 1213     | [Ones](https://judge.beecrowd.com/pt/problems/view/1213)                  |

**Atividade avaliativa:**

- Implementação da terceira questão da Atividade Avaliativa I.

### Unidade II — Funções, Ponteiros e Memória

**Período:** 22/09/2026 – 27/10/2026

- Funções.
- Tipos de recursão.
- Ponteiros.
- Alocação dinâmica de memória.
- Estruturas de dados elementares.
- Gerenciamento de memória.

**Atividades práticas:**

- Implementações utilizando funções.
- Exercícios envolvendo recursividade.
- Manipulação de ponteiros.
- Alocação e liberação dinâmica de memória.
- Construção de estruturas de dados elementares.

**Material complementar:**

- [BEC1121 — Projetos](https://docs.google.com/document/d/1_oCA5a8NAijGc_Jt6az6CZIkP7L0jrGlLeJWjHQeRFk/edit?usp=sharing)

### Unidade III — Organização, Depuração e Segurança

**Período:** 03/11/2026 – 15/12/2026

- Separação entre código-fonte e arquivos de cabeçalho.
- Ligação (Linking) e carga (Loading).
- Gerenciamento de código.
- Depuração (Debugging).
- Código seguro (Secure Coding).

**Objetivos práticos:**

- Desenvolver projetos organizados em múltiplos arquivos.
- Compreender o processo de compilação e ligação.
- Utilizar ferramentas de depuração.
- Identificar e corrigir erros de programação.
- Aplicar boas práticas de segurança e gerenciamento de memória.

## Tecnologias e ferramentas

| Tecnologia | Aplicação                              |
| ---------- | -------------------------------------- |
| C          | Linguagem de programação principal     |
| GCC        | Compilação                             |
| GDB        | Depuração                              |
| Beecrowd   | Resolução de problemas algorítmicos    |
| Git        | Controle de versão                     |
| GitHub     | Organização e documentação dos estudos |

## Organização do repositório

```text
BEC1121-Algoritmos-e-Estruturas-de-Dados-I/
│
├── unidade-I/
│   ├── introducao-c/
│   ├── compilacao/
│   ├── entrada-saida/
│   ├── operacoes-aritmeticas/
│   ├── operacoes-bitwise/
│   ├── tipos-de-dados/
│   ├── beecrowd/
│   │   ├── 1193-conversao-bases/
│   │   ├── 1138-contagem-digitos/
│   │   ├── 1212-aritmetica-primaria/
│   │   └── 1213-ones/
│   └── atividades/
│
├── unidade-II/
│   ├── funcoes/
│   ├── recursao/
│   ├── ponteiros/
│   ├── alocacao-dinamica/
│   ├── estruturas-de-dados/
│   └── gerenciamento-memoria/
│
├── unidade-III/
│   ├── arquivos-cabecalho/
│   ├── linking-loading/
│   ├── gerenciamento-codigo/
│   ├── depuracao/
│   └── codigo-seguro/
│
└── README.md
```

## Compilação e execução

Os programas podem ser compilados utilizando o GCC:

```bash
gcc -std=c11 -Wall -Wextra -pedantic main.c -o programa
```

Execução no Linux:

```bash
./programa
```

Execução no Windows:

```bash
programa.exe
```

## Objetivos de aprendizagem

- Desenvolver raciocínio lógico e pensamento computacional.
- Compreender os fundamentos da linguagem C.
- Implementar algoritmos para resolução de problemas.
- Dominar funções, recursividade e ponteiros.
- Compreender alocação dinâmica e gerenciamento de memória.
- Implementar estruturas de dados elementares.
- Organizar projetos utilizando módulos e cabeçalhos.
- Aplicar técnicas de depuração e desenvolvimento seguro.
- Desenvolver código eficiente, legível e reutilizável.

## Progresso da disciplina

- [ ] Unidade I — Fundamentos da Linguagem C
- [ ] Unidade II — Funções, Ponteiros e Memória
- [ ] Unidade III — Organização, Depuração e Segurança

---

\<p align="center">
&#x20; \*\*Moisés Lopes\*\*
&#x20; \<br>
&#x20; Engenharia de Computação — UFRN
&#x20; \<br>
&#x20; BEC1121 · 2026.2
\</p>
