# Miniguia de Estudos: Indrodução ao Python

## 🎯 Contexto e Objetivos
Escolhi o tema Indrodução ao Python porque quero me especializar no conhecimento sobre Inteligência Artificial e na criação de Agêntes Autônomos. E pra isso, torna-se imprescindível o conhecimento do assunto. O objetivo deste material é criar um guia rápido para consultas futuras e entender os conceitos principais do zero.

## 📚 Curadoria de Fontes
Para alimentar o NotebookLM, utilizei as seguintes fontes:
1. Curso Básico de Python - Aula 1 - Introdução ao Python (https://www.youtube.com/watch?v=g_R_Asf6Co0)
2. Introdução à programação com Python - Algorítmos e lógica de programação para iniciantes (https://www.kufunda.net/publicdocs/Python%20do%20ZERO%20à%20Programação%20Orientada%20a%20Objetos%20(Fernando%20Belomé%20Feltrin).pdf)
3. Introdução ao Python | Python Education | Google for Developers (https://developers.google.com/edu/python/introduction?hl=pt-br)
4. Python do ZERO à Programação Orientada por Objetos (https://www.academia.edu/43386855/Introdução_à_Programação_com_Python_Algoritmos_e_lógica_de_programação_para_iniciantes_2a_Edição?auto=download)

## 🤖 Engenharia de Prompts e "Cicatrizes"
Durante o estudo, testei várias formas de perguntar para a IA.

* **Prompt 1:** Conforme aprendido durante o curso, eu consegui estruturar um prompt ideal que respondeu bem às minhas dúvidas. Onde expliquei o contexto, e solicitei a explicação, utilidade, e funcionamento da ferramenta. Para posteriormente pedir para me ensinar.
* **Prompt utilizado:** Estou estudando engenharia de prompt e criação de agentes de ia. E pra isso eu acredito que é fundamental um conhecimento básico de python. Quero que você me explique o que é, pra que serve, e como funciona. Pra depois eu pedir pra você me ensinar a utilizar

* **Prompt 2:** Em seguida, solicitei exemplos práticos para minha necessidade. Explicando o porquê de ter escohido cada exemplo, e utilizando uma linguagem de fácil compreensão
* **Prompt utilizado:** Me dê exemplos práticos para a minha utilização da programação em python, pensando que eu sou um estudante de engenharia de prompt e estou querendo por em prática essas funcionalidades. Explique o porquê desses exemplos serem úteis pra mim, e utilize uma linguagem de fácil compreensão.

* **Prompt 3:** Por fim, solicitei que ele me expusesse as estruturas mais utilizadas e indispensáveis para meus estudos
* **Prompt utilizado:** Você sitou estruturas como if, elif, else, for... Me diga quais são as mais utilizadas, e as que são imprescindíveis para o meu conhecimento


## 📝 Miniguia de Estudo (Resultado Final)

### Resumo Estruturado
### Resumo Estruturado:
Fundamentos da Linguagem Python

1. Filosofia e Sintaxe Básica
* Python é uma linguagem de alto nível que valoriza a legibilidade, onde o simples é melhor que o complexo e o explícito é melhor que o implícito.
* A linguagem utiliza a indentação (espaçamento) para organizar os blocos de código e indicar a hierarquia das instruções, dispensando o uso excessivo de chaves ou pontuações.  * Ferramentas nativas essenciais incluem a função print() para exibir mensagens na tela e input() para capturar dados digitados pelo usuário.
2. Variáveis e Tipos de Dados
* Uma variável funciona como um espaço na memória do computador criado para guardar um valor ou informação.
* **Inteiros** (int): Representam números reais sem casas decimais.
* **Decimais** (float): Representam números de ponto flutuante (com casas decimais, separadas por ponto).
* **Textos** (string): Cadeias de caracteres alfanuméricos que devem estar sempre delimitadas por aspas simples ou duplas.
* **Booleanos** (bool): Representam estados lógicos ou binários, sendo verdadeiro (True / 1) ou falso (False / 0).
3. Operadores
* **Aritméticos**: Realizam cálculos, incluindo soma (+), subtração (-), multiplicação (*), divisão (/), divisão inteira (//), resto da divisão (%) e exponenciação (**).
* **Relacionais e Lógicos**: Avaliam expressões retornando verdadeiro ou falso, utilizando operadores lógicos como and (e), or (ou) e not (negação).
4. Estruturas de Controle de Fluxo
* **Condicionais**: O comando if (se) testa uma condição verdadeira para executar um bloco. O elif permite testar condições alternativas em sequência, e o else (senão) define o bloco executado caso todas as condições anteriores sejam falsas.
* **Repetições (Loops)**: O comando while repete um bloco de código continuamente enquanto uma condição for verdadeira. O comando for é utilizado para percorrer e iterar sobre itens em uma sequência.
5. Coleções de Dados
* **Listas**: Estruturas que permitem guardar diversos tipos de dados em uma única variável de forma indexada, com a contagem das posições sempre começando no índice 0.  * **Tuplas**: Funcionam de maneira semelhante às listas, sendo ideais para representar coleções de valores, mas com a grande diferença de serem imutáveis após sua criação.  * **Dicionários**: Armazenam dados no formato chave:valor, operando como um dicionário real onde uma palavra (chave) leva ao seu significado (valor).
6. Funções
* Declaradas com a palavra reservada def, as funções são blocos de código construídos para resolver tarefas específicas.
* Elas evitam a repetição de código, podendo receber parâmetros de entrada e usar o comando return para devolver um resultado ao restante do programa.  

### Glossário
* **Algoritmo:** É uma sequência lógica e um passo-a-passo a ser seguido para realizar uma tarefa ou resolver um problema.
* **Sintaxe:** São as "regras gramaticais" da linguagem de programação. É a maneira certa de se passar informações para a máquina para que ela consiga interpretar os comandos.
* **Indentação:** O alinhamento ou espaçamento (recuo) do texto à direita, usado no Python para definir visualmente onde começa e onde termina um bloco de código.
* **Variável:** Um espaço reservado na memória do computador usado para guardar valores e dados durante a execução do programa.
* **String:** Tipo de dado utilizado para representar textos ou sequências de caracteres alfanuméricos. Sempre devem estar entre aspas.
* **Lista:** Uma estrutura indexada que permite armazenar diversos dados de diferentes tipos dentro de uma única variável.
* **Dicionário:** Uma estrutra de dados organizada no formato chave:valor , permitindo associar um termo (chave) à um dado correspondente (valor)
 
### Prompts Reutilizáveis
Se eu quiser revisar ou aprofundar esse assunto no futuro, posso usar os seguintes prompts em ferramentas de LLM (como NotebookLM, Gemini, ou ChatGPT):
* **Para entender novos conceitos de forma simples**: "Aja como um professor de programação para iniciantes. Explique o conceito de [INSERIR CONCEITO, ex: Herança em POO] em Python utilizando uma analogia com situações do dia a dia. No final, mostre um exemplo de código curto e comentado."
* **Para correção e revisão de código (Troubleshooting)**: "Estou escrevendo um código em Python e ele está apresentando erro. Analise o trecho abaixo, explique qual é o problema (erro de sintaxe ou lógica) e sugira a correção. Código: [COLAR CÓDIGO]"
* **Para testar os conhecimentos (Quiz)**: "Gere 5 perguntas de múltipla escolha focadas em [INSERIR TEMA. ex: listas e dicionários] em Python para testar meus conhecimentos básicos. Mostre o gabarito apenas no final da sua resposta, com uma breve explicação de cada alternativa correta."
* **Para praticar a lógica de programação**: "Crie um desafio prático e rápido de programação em Python envolvendo [INSERIR TEMA, ex: estruturas de repetição]. Descreva o cenário do problema, o que o programa deve receber de entrada e o que deve mostrar na saída. **Não** escreva o código da resposta ainda, quero tentar resolver primeiro."
