# Estoque Fábrica

Controle de estoque da fábrica com leitor de código de barras.

Site publicado: https://claude.ai/artifact/SapxN2nGA2PPNBLSjuNDP4

## Arquivos

- `index.html`: a tela e as regras do estoque
- `produtos.js`: catálogo com nomes e códigos de barras (copiado da planilha "Cadastro de Produtos NUVI - Ex Sistemas")

## Como incluir um produto

Em `produtos.js`, acrescente uma linha no grupo certo:

```js
["Nome do produto", ["código de barras"], "código interno"],
```

Se um bipe valer uma caixa inteira, coloque a quantidade no fim: `["Nome", ["código"], "interno", 12]`.

Não mude o nome de um produto que já tem estoque lançado: o saldo é guardado pelo nome.

## Onde o saldo fica salvo

- No link do Claude: no banco de dados da página, igual em todos os aparelhos com acesso.
- No GitHub Pages ou abrindo o `index.html`: só no navegador daquele aparelho. Limpar os dados do navegador apaga o estoque.

Os dois não se misturam: escolha um para usar no dia a dia.
