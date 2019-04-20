## 1. Objetivo

O programa contido neste repositório tem como objetivo demonstrar uma aplicação prática para os algoritmos de ordenação O(n2) aprendidos no segundo módulo da disciplina Estrutura de Dados II.

## 2. Algoritmos
Foi usado:
* **Insertion Sort**: 

Algoritmo de ordenação, cujo funcionamento pode ser comparado a um jogador de cartas que ordena as cartas na mão (o jogador pega uma carta de cada vez e a insere na sua posição correta). No caso da utilização do algoritmo para ordenar estruturas de dados (arrays, listas, etc.), a estrutura em questão é percorrida e cada elemento vai sendo movido para sua posição correta, sendo colocado sempre antes/depois dos elementos maiores que ele, dependendo do tipo de ordenação (crescente ou decrescente).

O uso do algoritmo no sistema construído é justificada pela sua utilidade quando se utiliza pequenas entradas, além de ser de simples implementação e funcionar _no local_, ou seja, não se precisa alocar espaço adicional de memória.

## 3. Dicionário
* Variáveis

| Nome |       Função de Origem      | Tipo |
|:----:|:--------------------:|:----:|
| saved_words | global |  vector<vector<pair<int, char>>>(global)    |
| time_execution | global | floar(Global) |
| position | global | int |
| counter | global | int |
| file | main | FILE * |
| word | readWords | vector<pair<int,char>>(local) |
| aux | readWords | char |
| i | readWords/doWhatChildDo | int(local) |
| j | doWhatChildDo | int(local) |
| child | startProgram | pid_t(local)|
| ordened_word | doWhatChildDo | vector<pair<int, char>>(local) |
| key | doWhatChildDo | pair<int, char>(local) |
| fp | saveOrdenedWord/finishProgram | FILE *(local) |
| wd | writeMiddle | FILE *(local) |
| a | writeMiddle | char |

<sub>_***as variaveis que tiverem mais de uma função na coluna de função de origem são criadas em mais de uma função.**_<sub></br>


* Funções

| Assinatura |       Descrição      | Return |
|:----:|:--------------------:|:------:|
| FILE * openFile(FILE *)|  | FILE * |
| readWords(FILE *) |  | void |
| randomChacarter(vector<pair<int,char>> w)|  | void |
| getInit() |  | void |
| startProgram() |  | void |
| doWhatChildDo() |  | void |
| insertionSort(vector<pair<int, char>> w) |  | vector<pair<int, char>> |
| saveOrdenedWord(vector<pair<int, char>> w) |  | void |
| finishProgram()|  | void |
| writeBegin(FILE *fp) |  | void |
| writeMiddle(FILE *fp) |  | void |
| writeEnd(FILE *fp) |  | void |
| putFile(string e) |  | void |
| savedWords(vector<pair<int,char>> w) |  | void |


## 4. Funcionamento
O código descreve um programa que desordena palavras contidas em um arquivo .txt(words.txt) e reordena elas pelo periodo e a partir da linhas que o usuário desejar. Ele mostra quantas palavras foram ordenadas e salva o resultado final num arquivo .txt(ordened_words.txt) destacando as que foram ordenadas da seguinte forma:  

 * palavraNaoOrdenada

 * palavraNaoOrdenada

 * \*palavrasOrdenada\*

 * \*palavrasOrdenada\*