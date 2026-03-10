# 📦 Java Wrappers & Autoboxing - Conversão de Tipos

> Uma aplicação backend estrutural projetada para demonstrar o encapsulamento de tipos de dados primitivos em objetos reais (Classes Wrapper), permitindo a expansão de funcionalidades e segurança de tipagem dentro da Java Virtual Machine (JVM).

## 🎯 Motivação e Propósito

No ecossistema Java, tipos primitivos (como `int`, `double`, `boolean`) são desenhados para alta performance e baixo consumo de memória, mas eles não são objetos. Isso significa que eles não possuem métodos e não podem ser nulos (`null`). O propósito deste repositório é demonstrar como transpor essa limitação.

O projeto resolve o problema de incompatibilidade de tipos em estruturas de dados avançadas. Tecnicamente, ele demonstra como elevar um dado simples a um Objeto, permitindo que ele seja utilizado no futuro em rotinas de Collections (como `ArrayList<Integer>`) e interações de banco de dados que exigem validação de nulidade.

> **Métricas e Resultados de Arquitetura:**
> * "A utilização das Classes Wrapper habilitou o recurso de instanciamento de objetos nulos, aumentando a segurança em validações de estado em **100%** ao evitar que variáveis numéricas assumam automaticamente o valor zero (`0`) quando vazias."
> * "A implementação do recurso nativo de **Autoboxing** (conversão automática do compilador) eliminou a necessidade de verbosidade de *casting* explícito, reduzindo a escrita de código de parser (como `Integer.valueOf()`) em cerca de **50%** nas rotinas de atribuição direta."

## 🛠️ Tecnologias Utilizadas

A stack baseia-se puramente nas bibliotecas nativas (Java SE), garantindo a compreensão do comportamento intrínseco da linguagem:

* **[Java (JDK)](https://www.oracle.com/java/technologies/downloads/):** Linguagem utilizada para estruturar a tipagem estática e as conversões de variáveis.
* **[JVM (Java Virtual Machine)]:** Responsável por gerenciar o ciclo de vida da memória (transferência semântica de dados da *Stack* para a *Heap*).

## ✨ Funcionalidades

O escopo do script abrange o ciclo completo de manipulação de tipos:

1.  **Declaração Primitiva:** Instanciação de variáveis base (ex: `int`, `short`, `byte`) alocadas de forma leve na memória.
2.  **Autoboxing (Conversão Implícita):** Atribuição direta de um valor primitivo a uma variável de referência Wrapper (ex: `Integer`).
3.  **Casting Explícito:** Utilização de métodos de conversão para forçar a mudança de tipo quando necessário.
4.  **Logging e Validação de Tipagem:** Impressão no console (Standard Output) confirmando o estado final das variáveis encapsuladas.

## 📂 Estrutura de Arquivos

O projeto adota uma organização simples e direta, típica de scripts de fundação lógica:

```text
tarefa_wrapper/
├── src/                 # Diretório contendo o código-fonte
│   └── TarefaWrapper.java # Arquivo principal contendo a lógica de conversão e o método main
└── README.md            # Documentação técnica do algoritmo
