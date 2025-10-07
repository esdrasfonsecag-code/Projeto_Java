# Matrizes em Java - Representação Gráfica com Xadrez

Este repositório tem como objetivo **explicar o conceito de matrizes (arrays 2D) em Java** de forma visual, utilizando o **tabuleiro de xadrez** como exemplo.

---

## Objetivo

- Demonstrar **como funciona uma matriz em Java**.
- Mostrar **acesso a elementos por linhas e colunas** usando `[linha][coluna]`.
- Criar uma **representação gráfica do tabuleiro**, onde cada célula corresponde a uma posição da matriz.
- Tornar o aprendizado mais intuitivo, relacionando **posições do tabuleiro** com os **índices da matriz**.

---

## Representação Gráfica do Tabuleiro (2D)

|   | a | b | c | d | e | f | g | h |
|---|---|---|---|---|---|---|---|---|
| 8 | ♜ | ♞ | ♝ | ♛ | ♚ | ♝ | ♞ | ♜ |
| 7 | ♟ | ♟ | ♟ | ♟ | ♟ | ♟ | ♟ | ♟ |
| 6 |   |   |   |   |   |   |   |   |
| 5 |   |   |   |   |   |   |   |   |
| 4 |   |   |   |   |   |   |   |   |
| 3 |   |   |   |   |   |   |   |   |
| 2 | ♙ | ♙ | ♙ | ♙ | ♙ | ♙ | ♙ | ♙ |
| 1 | ♖ | ♘ | ♗ | ♕ | ♔ | ♗ | ♘ | ♖ |

> Cada linha (`8-1`) e coluna (`a-h`) corresponde a uma posição da matriz em Java.  
> Assim, é possível visualizar **como acessar elementos usando `[linha][coluna]`**, tornando o aprendizado de matrizes mais intuitivo.

---

## Código Java Compacto para Gerar o Tabuleiro

```java
public class TabuleiroXadrez {
    public static void main(String[] args) {
        String[][] t = {
            {"♖","♘","♗","♕","♔","♗","♘","♖"},
            {"♙","♙","♙","♙","♙","♙","♙","♙"},
            {".",".",".",".",".",".",".","."},
            {".",".",".",".",".",".",".","."},
            {".",".",".",".",".",".",".","."},
            {".",".",".",".",".",".",".","."},
            {"♟","♟","♟","♟","♟","♟","♟","♟"},
            {"♜","♞","♝","♛","♚","♝","♞","♜"}
        };

        for(int i=0;i<8;i++){
            System.out.print((8-i)+" | ");
            for(String c:t[i]) System.out.print(c+" ");
            System.out.println();
        }

        System.out.println("  ----------------");
        System.out.println("   a b c d e f g h");
    }
}
