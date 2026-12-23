# Como as pessoas respondem a uma escala Likert

**Pergunta principal:** como as pessoas respondem a cada item de uma escala Likert de 6 pontos sobre organização e disciplina, e qual é o perfil de quem respondeu?

Este é um exemplo de **análise descritiva** (serviço A): tabelas, gráficos e resumo das respostas de um questionário, sem testes de hipóteses.

📄 **Relatório completo:** [relatorio_likert_conscienciosidade.pdf](relatorio_likert_conscienciosidade.pdf)

## Principais resultados

- **Perfil:** 2.800 pessoas responderam, sendo 67,2% mulheres. A idade mediana é de 26 anos e o grupo mais comum (48,5% de quem informou a escolaridade) tem ensino superior incompleto.
- **Itens:** entre as frases positivas, a que mais "descreve bem" os respondentes é *"Sou exigente no meu trabalho."* (81,7% responderam de 4 a 6). Nas frases negativas o padrão é o inverso: só 26,6% disseram que *"Faço as coisas de forma descuidada."* os descreve de 4 a 6.
- **Escore geral:** entre as 2.707 pessoas que responderam os 5 itens, o escore médio é de 4,26 em uma escala de 1 a 6.
- **Por grupo (só descritivo, sem testes):** o escore médio é de 4,14 entre os homens e 4,32 entre as mulheres, e vai de 4,07 (até 20 anos) a 4,43 (mais de 40 anos).

## O que a análise faz

- Descreve o perfil de quem respondeu (sexo, idade e escolaridade).
- Mostra a distribuição das respostas em cada item, em gráfico e tabela, usando frequências, porcentagens e mediana, porque a escala Likert é ordinal.
- Inverte os itens escritos de forma negativa e calcula um escore resumo por pessoa.

## Limitações

- Os respondentes escolheram responder um questionário na internet, então não representam uma população.
- As respostas são autorrelatos.
- Há dados faltantes e idades que podem ser erros de preenchimento (de 3 a 86 anos), que não foram corrigidos.
- Não há testes estatísticos: as diferenças entre grupos são só descritivas.

## Dados e como reproduzir

Os dados são do conjunto `bfi` do pacote `psych` do R (questionário de personalidade respondido pela internet), com 5 itens de conscienciosidade (C1 a C5). Os textos dos itens são traduções livres do original em inglês.

Para reproduzir: instale o R, o RStudio e o Quarto, instale os pacotes `dplyr`, `tidyr`, `ggplot2`, `knitr` e `psych`, abra `relatorio_likert_conscienciosidade.qmd` e clique em **Render**.

## Arquivos

- `relatorio_likert_conscienciosidade.qmd`: código e texto do relatório.
- `relatorio_likert_conscienciosidade.pdf`: relatório pronto.

Feito por Víctor Marcellus, graduando em Estatística. Outros exemplos: [github.com/Victor-Marcellus](https://github.com/Victor-Marcellus).
