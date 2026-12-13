# Partes Iguais

Jogo educativo para o navegador, feito para o 3º ano do Ensino Fundamental, com a habilidade da BNCC:

- **(EF03MA09)** Associar o quociente de uma divisão com resto zero de um número natural por 2, 3, 4, 5 e 10 às ideias de metade, terça, quarta, quinta e décima partes.

**Jogar:** https://lorenzoficher.github.io/jogo-partes-iguais/

## Atividades

Cada conteúdo tem a sua atividade, com cor própria no menu: **Metade (÷2)**, **Terça parte (÷3)**, **Quarta parte (÷4)**, **Quinta parte (÷5)**, **Décima parte (÷10)** e o **Desafio Misturado**. Em cada uma, a criança escolhe o nível. Cada fase (atividade + nível) tem um banco de **25 perguntas diferentes**. Cada rodada tira 5 delas, de tipos variados, e uma pergunta só volta depois que as 25 saíram. Todas as divisões são exatas.

| Nível | Números | Tipos de pergunta |
|---|---|---|
| Fácil | até 20 | Separar objetos em grupos tocando neles · contar um grupo já separado · escolher o desenho com grupos iguais · escolher o cesto com a parte certa · certo ou errado, com desenho |
| Médio | até 50 | Pergunta direta (com botão de ajuda) · conta de dividir · certo ou errado · escolher o desenho · "para achar a quinta parte, divido por…". No Misturado: "8 é que parte de 24?" e "24 ÷ 3 é o mesmo que achar…" |
| Difícil | até 100 | Situações do dia a dia · quanto sobrou depois de tirar a parte · comparar partes do mesmo número · comparar partes de números diferentes |

As alternativas erradas ficam perto da resposta certa: são outra parte do mesmo número (por exemplo, a terça parte no lugar da quarta) ou números vizinhos do resultado. No erro, o jogo mostra uma frase curta sobre o engano e um desenho dos grupos iguais, e a criança tenta de novo. No fim, ganha de 1 a 3 estrelas, conforme os acertos de primeira. Com 3 estrelas nos três níveis de uma atividade, ganha a medalha.

## Para o professor

- Funciona no celular e no computador, sem internet depois de aberto. É um único arquivo (`index.html`), sem imagens nem bibliotecas externas.
- Cada criança joga sozinha e digita o próprio nome. As estrelas ficam guardadas por nome, só no navegador de cada aparelho.
- Para ajustar números, textos e a mistura de perguntas, edite o bloco **1. CONFIGURAÇÕES FÁCEIS DE AJUSTAR**, no início do código. Por exemplo: `PERGUNTAS_POR_FASE`, `TIPOS_POR_NIVEL`, `NIVEIS`, `SITUACOES` e `DISTANCIA_MINIMA`.
