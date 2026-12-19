<img src="https://raw.githubusercontent.com/eve-forecasting/.github/main/logo.png" width="96" alt="Eve Forecasting">

# Eve Forecasting

Modelos de probabilidade para futebol, medidos de forma honesta: sem vazamento de dados, sempre comparados ao mercado e com teste cego antes de qualquer conclusão.

## Projetos

| Projeto | O que é | Situação |
|---|---|---|
| [dupla-chance-backtest](https://github.com/eve-forecasting/dupla-chance-backtest) | Probabilidades para 1X2 e Dupla Chance, com decisão 1h antes do jogo e backtest auditado | teste ao vivo congelado desde 19/12/2026 |

## Como trabalhamos

- **Só o passado.** Cada previsão usa apenas dados anteriores ao jogo previsto.
- **Contra o mercado.** O modelo precisa ganhar da Pinnacle 1h antes do jogo em Log Loss e em CLV, e não só em ROI.
- **Feature só entra se provar.** Cada feature nova passa por um teste com controle positivo, em blocos que só andam para frente, e é descartada se não melhorar.
- **Teste cego.** O ano de prova só é aberto depois que as regras estão fechadas, e os resultados ruins também são publicados.
- **Sem promessa de lucro.** O backtest mostra o que aconteceu no passado, com intervalo de confiança.
