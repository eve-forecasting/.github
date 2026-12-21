# Eve Forecasting

**Modelos de probabilidade para mercados de futebol**, construídos com dados point-in-time (só o que existia antes de cada jogo), calibrados e comparados às odds reais do mercado.

<p>
  <a href="https://eve-forecasting.github.io"><img alt="Site" src="https://img.shields.io/badge/site-eve--forecasting.github.io-2DD4BF?style=flat-square&labelColor=0B1F3A"></a>
  <img alt="Python" src="https://img.shields.io/badge/Python-LightGBM-2DD4BF?style=flat-square&labelColor=0B1F3A">
  <img alt="Futebol" src="https://img.shields.io/badge/futebol-escanteios%20%C2%B7%20cart%C3%B5es-2DD4BF?style=flat-square&labelColor=0B1F3A">
</p>

## Projetos

| Projeto | Mercado | O que é |
|---|---|---|
| [**eve-corners-model**](https://github.com/eve-forecasting/eve-corners-model) | Escanteios | Probabilidades e odds justas para o total de escanteios no tempo regulamentar: coleta (PitchAPI e BetsAPI), dataset point-in-time, LightGBM + Binomial Negativa calibrado e gates de produção. |
| [**eve-soccer-cards**](https://github.com/eve-forecasting/eve-soccer-cards) *(privado)* | Cartões | Distribuição de cartões por partida e preço das linhas Over/Under Asian Total Cards da Bet365, com validação point-in-time, backtest com odds reais e recomendações de aposta. |

## Como trabalhamos

- **Point-in-time.** Cada feature usa só o que estava disponível no instante da decisão.
- **Calibração antes de preço.** Probabilidade bem calibrada vem antes de qualquer aposta.
- **Backtest com odds reais.** O modelo é medido contra o preço que a casa oferecia na época.
- **Gates de produção.** Integridade, estabilidade e paridade treino ↔ serving são checadas automaticamente.

## Equipe

| <a href="https://github.com/gottenw"><img src="https://github.com/gottenw.png?size=120" width="72" alt="João Claudino"><br>João Claudino</a> | <a href="https://github.com/ThiagoPeixoto81"><img src="https://github.com/ThiagoPeixoto81.png?size=120" width="72" alt="Thiago Peixoto"><br>Thiago Peixoto</a> | <a href="https://github.com/evertonreis1"><img src="https://github.com/evertonreis1.png?size=120" width="72" alt="Everton Reis"><br>Everton Reis</a> |
|:---:|:---:|:---:|

<sub>Conteúdo de pesquisa. Sem promessa de lucro. Apostas são para maiores de 18 anos.</sub>
