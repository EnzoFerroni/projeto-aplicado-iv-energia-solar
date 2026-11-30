# Roteiro do vídeo de apresentação

Duração pedida: de 5 a 10 minutos. Depois de publicar no YouTube, colocar o link no README e na
seção Apresentação do notebook.

| Tempo | Parte | O que mostrar |
|---|---|---|
| 0:00 a 0:45 | Equipe e problema | Integrantes. A MMGD solar cresce rápido, mas não há previsões públicas por estado. Pergunta de pesquisa do README. |
| 0:45 a 1:30 | Justificativa e ODS | Planejamento da rede e efeito da Lei nº 14.300/2022. ODS 8, 11 e 16 (metas 16.6 e 16.10, dados abertos). |
| 1:30 a 2:15 | Trabalhos relacionados | Costa et al. (2023), Tokuue (2024), PDE 2035 da EPE. O que o projeto acrescenta: previsão mensal por UF. |
| 2:15 a 3:30 | Dados e EDA | Base da ANEEL (4,67 milhões de registros), limpeza, série mensal. Gráficos `eda_serie_nacional.png` e `eda_stl.png`: tendência forte, sazonalidade fraca, quebra da lei. |
| 3:30 a 5:30 | Métodos | Pipeline (`pipeline_solucao.png`). Referências simples, ETS, SARIMA e SARIMAX, Prophet, LightGBM global com uma UF por região, combinação. Treino, validação, teste e origem móvel. Métricas MAE, RMSE, MAPE e MASE. |
| 5:30 a 7:30 | Resultados | `resultado_comparacao_modelos.png`: o ingênuo vence na média, a combinação é a melhor técnica. Prophet e LightGBM vencem na origem de 11/2023, logo depois da queda. `resultado_previsao_final.png`: de 9,3 a 9,7 GW nos próximos 12 meses. Tabela das cinco UFs. |
| 7:30 a 8:30 | Desafios | Quebras da lei, meses recentes incompletos, migração do SISGD, poucos dados para Prophet e LightGBM. |
| 8:30 a 9:30 | Melhorias e conclusão | Conferir com a EPE, modelar conexões, variáveis explicativas, modelo de Bass, previsão hierárquica. Mensagem final: em séries com quebra, métodos simples são difíceis de bater e a combinação é a técnica mais robusta. |

Dica: gravar a tela com o notebook aberto no GitHub ou no Colab, mostrando as figuras de cada parte.
