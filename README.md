<h1 align="center">Programação Avançada em C</h1>

<p align="center">
  <b>Curso no YouTube · 340 exercícios · 3 semanas · Projeto final: um piano no terminal do Linux</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c" alt="C">
  <img src="https://img.shields.io/badge/Universidade-UFRN-orange?style=for-the-badge" alt="UFRN">
  <img src="https://img.shields.io/badge/Período-2026.2-green?style=for-the-badge" alt="Período 2026.2">
  <img src="https://img.shields.io/badge/Disciplina-BEC1121-purple?style=for-the-badge" alt="BEC1121">
  <img src="https://img.shields.io/badge/Canal-Moisés%20Labs-red?style=for-the-badge&logo=youtube&logoColor=white" alt="Moisés Labs">
</p>

<p align="center">
  <i>"Seja forte e corajoso! Mãos ao trabalho! Não tenha medo nem desanime, pois Deus, o Senhor, o meu Deus, está com você. Ele não o deixará nem o abandonará até que se termine toda a construção do templo do Senhor."</i><br>
  (1 Crônicas 28, 20)
</p>

---

## Sumário

- [Sobre](#sobre)
- [O curso no YouTube](#o-curso-no-youtube)
- [Plano de 3 semanas](#plano-de-3-semanas)
- [Conteúdo programático da disciplina](#conteúdo-programático-da-disciplina)
- [Beecrowd](#beecrowd)
- [Projeto final: Psalmody no Linux](#projeto-final-psalmody-no-linux)
- [Tecnologias e ferramentas](#tecnologias-e-ferramentas)
- [Organização do repositório](#organização-do-repositório)
- [Compilação e execução](#compilação-e-execução)
- [Como estudar com este repositório](#como-estudar-com-este-repositório)
- [Objetivos de aprendizagem](#objetivos-de-aprendizagem)
- [Progresso](#progresso)
- [Agradecimentos](#agradecimentos)

---

## Sobre

Este repositório reúne materiais de estudo, exercícios práticos, algoritmos e implementações da disciplina **Algoritmos e Estruturas de Dados I (BEC1121)**, do curso de Engenharia de Computação da **Universidade Federal do Rio Grande do Norte (UFRN)**, no **Departamento de Computação e Tecnologia (DCT)**.

A disciplina vai dos fundamentos da programação em C (compilação, tipos de dados e operações) até ponteiros, alocação dinâmica, estruturas de dados, gerenciamento de memória, depuração e código seguro.

O objetivo é construir uma base sólida em programação estruturada, entender como os programas funcionam por dentro e aplicar técnicas para escrever software eficiente e organizado.

## O curso no YouTube

Nas férias, o conteúdo da disciplina vira um curso no canal **Moisés Labs**:

- **340 exercícios** divididos em **17 tópicos** (20 por tópico).
- Cada tópico ganha vídeos resolvendo as questões, que também servem de revisão para as provas.
- Os slides têm um **slide de rascunho** a cada 5 questões, para pausar o vídeo e resolver no papel.

| Recurso | Link |
| ------- | ---- |
| Canal no YouTube | [Moisés Labs](#) |
| Playlist do curso | [Curso de C do Zero](#) |
| Slides (LaTeX/Beamer) | [`slides/`](slides/) |
| Lista de exercícios (LaTeX) | [`exercicios/`](exercicios/) |

> Troque os `#` pelos links reais quando publicar.

## Plano de 3 semanas

Cada semana corresponde a uma unidade da disciplina. A regra é simples: separe uns papéis, rabisque o máximo que puder e mãos ao código.

### Semana 1: Fundamentos da Linguagem C

| # | Tópico | Exercícios | Vídeo |
| - | ------ | :--------: | :---: |
| 1 | Linguagem C | 20 | - |
| 2 | Compilação e interpretação | 20 | - |
| 3 | Entrada e saída | 20 | - |
| 4 | Operações aritméticas | 20 | - |
| 5 | Operações bit a bit | 20 | - |
| 6 | Tipos de dados | 20 | - |

### Semana 2: Funções, Ponteiros e Memória

| # | Tópico | Exercícios | Vídeo |
| - | ------ | :--------: | :---: |
| 7 | Funções | 20 | - |
| 8 | Tipos de recursão | 20 | - |
| 9 | Ponteiros | 20 | - |
| 10 | Alocação dinâmica de memória | 20 | - |
| 11 | Estruturas de dados elementares | 20 | - |
| 12 | Gerenciamento de memória | 20 | - |

### Semana 3: Organização, Depuração e Segurança

| # | Tópico | Exercícios | Vídeo |
| - | ------ | :--------: | :---: |
| 13 | Separação entre código e cabeçalhos | 20 | - |
| 14 | Ligação e carga | 20 | - |
| 15 | Gerenciamento de código | 20 | - |
| 16 | Depuração | 20 | - |
| 17 | Código seguro | 20 | - |

## Conteúdo programático da disciplina

### Unidade I: Fundamentos da Linguagem C

**Período:** 11/08/2026 a 16/09/2026

- Linguagem C
- Compilação e interpretação
- Entrada e saída de dados
- Operações aritméticas
- Operações bit a bit (bitwise)
- Tipos de dados

**Atividade avaliativa:** implementação da terceira questão da Atividade Avaliativa I.

### Unidade II: Funções, Ponteiros e Memória

**Período:** 22/09/2026 a 27/10/2026

- Funções
- Tipos de recursão
- Ponteiros
- Alocação dinâmica de memória
- Estruturas de dados elementares
- Gerenciamento de memória

**Atividades práticas:**

- Implementações com funções
- Exercícios de recursividade
- Manipulação de ponteiros
- Alocação e liberação dinâmica de memória
- Construção de estruturas de dados elementares

**Material complementar:** [BEC1121, Projetos](https://docs.google.com/document/d/1_oCA5a8NAijGc_Jt6az6CZIkP7L0jrGlLeJWjHQeRFk/edit?usp=sharing)

### Unidade III: Organização, Depuração e Segurança

**Período:** 03/11/2026 a 15/12/2026

- Separação entre código-fonte e arquivos de cabeçalho
- Ligação (linking) e carga (loading)
- Gerenciamento de código
- Depuração (debugging)
- Código seguro (secure coding)

**Objetivos práticos:**

- Desenvolver projetos organizados em múltiplos arquivos
- Entender o processo de compilação e ligação
- Usar ferramentas de depuração
- Identificar e corrigir erros de programação
- Aplicar boas práticas de segurança e de gerenciamento de memória

## Beecrowd

Problemas da Unidade I:

| Problema | Descrição |
| :------: | --------- |
| 1193 | [Conversão entre Bases](https://judge.beecrowd.com/pt/problems/view/1193) |
| 1138 | [Contagem de Dígitos](https://judge.beecrowd.com/pt/problems/view/1138) |
| 1212 | [Aritmética Primária](https://judge.beecrowd.com/pt/problems/view/1212) |
| 1213 | [Ones](https://judge.beecrowd.com/pt/problems/view/1213) |

## Projeto final: Psalmody no Linux

Depois das três semanas, vamos construir um **piano funcional no terminal**, rodando no **Linux**.

A ideia é **portar o Psalmody**, o pianinho do buzzer do PC, para o Linux, passando o código original de **HolyC** ("C sagrado") para **C**.

Tudo o que treinamos nos 340 exercícios entra no projeto:

| Tópico do curso | Onde aparece no piano |
| --------------- | --------------------- |
| Entrada e saída | Leitura das teclas no terminal |
| Operações bit a bit | Manipulação de estados e máscaras |
| Ponteiros e memória | Estruturas das notas e buffers |
| Estruturas de dados | Sequências de notas e músicas |
| Código e cabeçalhos | Projeto dividido em módulos |
| Makefile e Git | Build e versionamento |
| Depuração e código seguro | Testes com GDB, Valgrind e sanitizers |

**Roteiro previsto:**

- [ ] Estudar o código original do Psalmody em HolyC
- [ ] Mapear as teclas do teclado para as notas do piano
- [ ] Definir como o som será produzido no Linux (a decidir)
- [ ] Portar o código de HolyC para C
- [ ] Dividir o projeto em módulos (`.h` e `.c`)
- [ ] Criar o `Makefile`
- [ ] Testar e depurar (GDB, Valgrind, AddressSanitizer)
- [ ] Gravar o vídeo do projeto

O projeto ficará em [`projeto-psalmody/`](projeto-psalmody/).

## Tecnologias e ferramentas

| Tecnologia | Aplicação |
| ---------- | --------- |
| C | Linguagem principal |
| GCC | Compilação |
| GDB | Depuração |
| Valgrind / AddressSanitizer | Detecção de erros de memória |
| Make | Automação da compilação |
| Beecrowd | Resolução de problemas algorítmicos |
| Git e GitHub | Versionamento e documentação dos estudos |
| LaTeX (Beamer) | Slides e lista de exercícios |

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
├── projeto-psalmody/
├── exercicios/        # lista de exercícios em LaTeX
├── slides/            # slides do canal em Beamer
│
└── README.md
```

## Compilação e execução

Compile com o GCC:

```bash
gcc -std=c11 -Wall -Wextra -pedantic main.c -o programa
```

Para depurar e detectar erros de memória, use:

```bash
gcc -std=c11 -Wall -Wextra -pedantic -g -fsanitize=address,undefined main.c -o programa
```

Execução no Linux:

```bash
./programa
```

Execução no Windows:

```bash
programa.exe
```

Para compilar os slides e a lista de exercícios (rode duas vezes, por causa do sumário):

```bash
pdflatex slides/slides_exercicios_c.tex
pdflatex exercicios/lista_exercicios_c.tex
```

## Como estudar com este repositório

1. Leia a questão e **pause o vídeo**.
2. Pegue papel, rabisque e tente resolver sozinho.
3. Escreva o código na pasta do tópico.
4. Compile com `-Wall -Wextra` e corrija todos os avisos.
5. Volte ao vídeo e compare com a resolução.
6. Marque o exercício na lista.

## Objetivos de aprendizagem

- Desenvolver raciocínio lógico e pensamento computacional
- Entender os fundamentos da linguagem C
- Implementar algoritmos para resolver problemas
- Dominar funções, recursividade e ponteiros
- Entender alocação dinâmica e gerenciamento de memória
- Implementar estruturas de dados elementares
- Organizar projetos com módulos e cabeçalhos
- Aplicar técnicas de depuração e desenvolvimento seguro
- Escrever código eficiente, legível e reutilizável

## Progresso

- [ ] Unidade I: Fundamentos da Linguagem C
- [ ] Unidade II: Funções, Ponteiros e Memória
- [ ] Unidade III: Organização, Depuração e Segurança
- [ ] Projeto final: Psalmody no Linux

## Agradecimentos

À minha **família**, à minha **avó** e aos meus **pais**, e a todos que tornam possíveis esses aprendizados. Ao **Departamento de Computação e Tecnologia (DCT)** da UFRN.

> "Às vezes você tem que correr antes de aprender a andar." (Tony Stark, *Homem de Ferro*, 2008)

---

<p align="center">
  <b>José Moisés Lopes da Silva</b><br>
  Canal <b>Moisés Labs</b><br>
  Engenharia de Computação, UFRN<br>
  BEC1121 · 2026.2
</p>
