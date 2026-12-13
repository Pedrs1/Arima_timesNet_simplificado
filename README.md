# ARIMA vs. TimesNet simplificado — previsão de retornos em ativos financeiros

Código do Trabalho de Conclusão de Curso de **Pedro Lucas Ferreira da Silva** (Administração, UFPB — Campus III, Bananeiras-PB, 2025; defesa em 13/10/2025, nota 10; orientador: Prof. Dr. Gustavo Correia Xavier).

> *Aprimorando previsões de retornos em ativos financeiros: uma abordagem híbrida com ARIMA e o modelo TimesNet.*

## Pergunta

Modelos clássicos de séries temporais (ARIMA) ou redes neurais convolucionais inspiradas no TimesNet preveem melhor o comportamento de índices financeiros globais — e em que condições cada um vence?

## Ativos analisados

Ibovespa (^BVSP), S&P 500 (^GSPC), DAX (^GDAXI), FTSE (^FTSE), Nikkei 225 (^N225), Hang Seng (^HSI) e ouro (GC=F), com dados do Yahoo Finance via `yfinance`. Além da frequência diária, há backtesting em alta frequência (candles de 1h, janela de 251 dias).

## Notebooks

| Notebook | Conteúdo |
|---|---|
| [`notebooks/01_arima.ipynb`](notebooks/01_arima.ipynb) | Seleção da ordem (p, d, q) por grid search por ativo, previsão e métricas (RMSE, MAE, MAPE, SMAPE), incluindo alta frequência |
| [`notebooks/02_timesnet_simplificado.ipynb`](notebooks/02_timesnet_simplificado.ipynb) | Rede convolucional 1D em PyTorch inspirada no TimesNet, com otimização de hiperparâmetros via Optuna e avaliação diária e em 1h |

## Nota de transparência sobre o "TimesNet"

A implementação neural deste repositório é uma **versão simplificada inspirada no TimesNet**: duas camadas `Conv1d` + camada densa. Ela **não** reproduz os componentes centrais do artigo original (descoberta de períodos por FFT e TimesBlocks 2D com Inception). O nome foi mantido com o qualificador "simplificado" para preservar o vínculo com o TCC sem superestimar a arquitetura.

## Alguns resultados registrados nos notebooks

**ARIMA — melhores ordens encontradas por grid search (diário):**

| Ativo | Ordem (p, d, q) |
|---|---|
| Nikkei 225 (^N225) | (0, 1, 3) |
| Ibovespa (^BVSP) | (5, 1, 5) |
| Hang Seng (^HSI) | (0, 0, 5) |
| S&P 500 (^GSPC) | (5, 1, 5) |
| Ouro (GC=F) | (4, 1, 3) |
| DAX (^GDAXI) | (3, 1, 2) |
| FTSE (^FTSE) | (1, 1, 1) |

**TimesNet simplificado — alta frequência (1h, 251 dias), conjunto de teste:**

| Ativo | MAPE | R² |
|---|---|---|
| Ibovespa (^BVSP) | 0,20% | 0,981 |
| S&P 500 (^GSPC) | 0,38% | 0,883 |
| DAX (^GDAXI) | 0,43% | 0,851 |

## Conclusões do TCC

- O ARIMA se sai bem em cenários de baixo sinal e alto ruído, típicos de retornos financeiros.
- Deep learning não é universalmente superior: o ganho depende do ativo, da frequência e da janela.
- Abordagens híbridas e janelas móveis podem reduzir erros de previsão em certos cenários.

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

Os notebooks foram desenvolvidos no Google Colab; células de instalação foram removidas e as dependências estão em `requirements.txt`. Os dados são baixados na execução via `yfinance`, então os resultados variam conforme a data da coleta.

## Limitações

- Código de pesquisa de TCC, não um sistema de trading: sem custos de transação, slippage ou gestão de risco de carteira.
- Métricas de erro de previsão não implicam rentabilidade.
- A arquitetura neural é simplificada em relação ao TimesNet original (ver nota acima).

## Licença

MIT — ver [LICENSE](LICENSE).
