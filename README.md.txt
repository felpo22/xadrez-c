README.md 

Simulador de Movimentos de Xadrez em C
 Descrição do Projeto;

Este projeto simula os movimentos básicos e avançados de peças de xadrez (Torre, Bispo, Rainha e Cavalo) usando a linguagem C.
O programa exibe um tabuleiro 8x8 e marca com '*' todas as posições possíveis de movimento da peça escolhida pelo usuário. A posição atual da peça é indicada com P.

 Objetivos;

Aplicar estruturas de repetição simples (for, while, do-while) para movimentação da Torre, Bispo e Rainha.

Aplicar loops aninhados para simular o movimento em “L” do Cavalo.

Aplicar recursividade e múltiplas condições para movimentos avançados das peças (diagonais do Bispo e Rainha).

Desenvolver lógica de programação com matrizes, funções e controle de fluxo.

Estruturas aplicadas

Estrutura	Aplicação
for	Iteração sobre linhas e colunas do tabuleiro, Torre e Rainha
while	Movimentos diagonais recursivos do Bispo e Rainha
do-while	Pode ser usado em validação de movimentos ou iteração mínima
Loops aninhados	Movimento em “L” do Cavalo
Recursividade	Marcação das diagonais do Bispo e Rainha

Compilar o código:

gcc main.c -o xadrez

Executar o programa:

./xadrez

Inserir os dados solicitados:

Linha (1 a 8)

Coluna (1 a 8)

Tipo de peça (Torre, Bispo, Rainha ou Cavalo)

Exemplo de Uso;

Digite a posição inicial da peça (linha 1-8, coluna 1-8):
Linha: 4
Coluna: 4

Escolha a peça:
1 - Torre
2 - Bispo
3 - Rainha
4 - Cavalo

Saída esperada para Rainha:

   a b c d e f g h
8 . . * . * . . .
7 . * . * . * . .
6 * . * . * . * .
5 . * . P . * . .
4 * . * . * . * .
3 . * . * . * . .
2 * . * . * . * .
1 . . * . * . . .
   a b c d e f g h

'*' indica posições possíveis de movimento, P indica a posição da peça.

Conclusão

Este projeto demonstra a aplicação prática de estruturas de repetição, recursividade e loops aninhados na simulação de movimentos de xadrez.
Permite compreender como cada peça se movimenta e como a lógica de programação pode simular regras de jogos complexos.



