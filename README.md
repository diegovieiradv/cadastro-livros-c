# Cadastro de livros em C

Aplicação de terminal para manter um acervo de exemplo. O menu permite cadastrar e listar livros, pesquisar por código e ordenar por ano de publicação.

## Como executar ou explorar

O projeto usa C11. Compile com `cmake -S . -B build` e `cmake --build build` se tiver CMake 4.0 ou superior. Também é possível compilar diretamente com `cc -std=c11 main.c -o livraria` e executar `./livraria` no Linux ou macOS.

## Escopo e aprendizado

O [main.c](main.c) contém o menu, a estrutura `Livro` e a ordenação. Os dados ficam em memória e são perdidos ao encerrar. É um exercício de estruturas, vetores, busca e ordenação.

O acervo aceita até 20 livros. O código `5` encerra a rotina de busca; portanto, não use esse código para um livro que deseje pesquisar. A compilação direta em C11 e os fluxos de cadastro, busca positiva e negativa, ordenação crescente e saída foram verificados com dados fictícios.
