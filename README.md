# 🚀 Lista de Exercícios em Java — Estruturas Básicas, Strings e Menu Interativo

## 📖 Sobre o Projeto
Este repositório apresenta a implementação de uma lista de exercícios da disciplina **Algoritmos e Programação**, desenvolvida em **Java** com foco na prática dos fundamentos da programação no primeiro semestre. A aplicação foi construída como um programa único executado via terminal, utilizando um menu interativo com estrutura switch-case para permitir a seleção de cada exercício de forma simples e organizada. O projeto aborda impressão em console, cálculos matemáticos, manipulação de strings, contagem de caracteres, entrada de dados com Scanner e controle de fluxo com estruturas condicionais e de repetição.

## 🎯 Objetivos da Atividade
- Consolidar conceitos básicos de lógica de programação
- Praticar o uso de switch-case em menus
- Trabalhar com entrada de dados utilizando Scanner
- Aplicar estruturas de repetição como for e do-while
- Desenvolver lógica para contagem e classificação de caracteres
- Implementar cálculos matemáticos com fórmulas prontas
- Resolver questões de múltipla escolha com limite de tentativas
- Relacionar programação com conteúdos de outra disciplina do semestre

## ⚙️ Estrutura da Aplicação
O ponto de entrada da aplicação está no arquivo ListaExerciciosJava.java.
A organização interna do programa foi definida da seguinte forma:
- main → controla o fluxo principal da aplicação
- menu principal → apresenta as opções disponíveis ao usuário
- exercicio1 → imprime um desenho em ASCII no console
- exercicio2 → calcula a distância entre dois pontos na superfície da Terra
- exercicio3 → conta letras, espaços, números e outros caracteres em uma string
- exercicio4 → executa uma questão de múltipla escolha sobre Interação Humano-Computador utilizando switch e do-while
Essa estrutura mantém o código mais organizado, facilita a leitura e separa a lógica de cada exercício em blocos independentes.

## ▶️ Fluxo de Execução
Ao iniciar o programa, o usuário visualiza um menu com as opções disponíveis.
- 1 → imprime o desenho em caracteres
- 2 → executa o cálculo de distância geográfica
- 3 → analisa uma frase informada pelo usuário
- 4 → apresenta uma questão de múltipla escolha sobre IHC
- 0 → encerra a aplicação
Após a execução de cada exercício, o sistema retorna automaticamente ao menu principal até que o usuário escolha sair.

## 💻 Exercícios Desenvolvidos
### 1. Impressão de Desenho em ASCII
Exibe no console uma figura montada com caracteres especiais, trabalhando a saída formatada com System.out.println.

### 2. Distância entre Dois Pontos na Superfície da Terra
Calcula a distância entre duas coordenadas geográficas utilizando a fórmula trigonométrica fornecida no enunciado, considerando o raio da Terra igual a 6371.01 km. Neste exercício foram utilizados variáveis do tipo double, conversão de graus para radianos com Math.toRadians, funções trigonométricas da classe Math e exibição do resultado no console.

### 3. Contagem de Letras, Espaços, Números e Outros Caracteres
Lê uma string digitada pelo usuário e percorre cada caractere individualmente para classificar e contabilizar letras, espaços, números e outros símbolos. Foram utilizados Scanner, String, laço for e métodos da classe Character.

### 4. Questão de Múltipla Escolha com switch e do-while
Apresenta uma pergunta com cinco alternativas sobre Interação Humano-Computador, utilizando as Heurísticas de Nielsen. O usuário pode tentar até 3 vezes. Caso acerte, o sistema informa a tentativa; caso contrário, exibe mensagem de erro após as três tentativas.


## ▶️ Como Compilar e Executar
Compilar: javac ListaExerciciosJava.java  
Executar: java ListaExerciciosJava

## ✅ Conceitos Utilizados
- saída de dados com System.out.println
- entrada de dados com Scanner
- estruturas condicionais (if, else, switch-case)
- estruturas de repetição (for, do-while)
- métodos em Java
- manipulação de String
- classificação de caracteres
- operações matemáticas com a classe Math
- organização de código por responsabilidades

## 💡 Boas Práticas Aplicadas
- separação da lógica em métodos
- reutilização do mesmo objeto Scanner entre os exercícios
- menu organizado e de fácil navegação
- código legível e adequado para iniciantes

## 🎓 Relação com a Formação Acadêmica
Este projeto contribui para o desenvolvimento de habilidades fundamentais como raciocínio lógico, controle de fluxo, manipulação de dados e organização de código. Também integra conceitos da disciplina de Interação Humano-Computador, reforçando a importância da usabilidade e da experiência do usuário.

## 🧩 Conclusão
A aplicação reúne múltiplos exercícios em um único programa simples e funcional, demonstrando organização, clareza e boas práticas desde o início da formação.

## 👨‍💻 Autor
Gabriella Chagas  
Estudante de Análise e Desenvolvimento de Sistemas  
