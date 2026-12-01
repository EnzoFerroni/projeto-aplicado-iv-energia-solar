<img src="figuras/mackenzie_logo.jpg" width="25%" align="right"/>

# Análise e Previsão do Crescimento da Energia Solar Distribuída no Brasil

**Projeto Aplicado IV — Ciência de Dados EaD — 2026/02**
Universidade Presbiteriana Mackenzie — Faculdade de Computação e Informática

[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EnzoFerroni/projeto-aplicado-iv-energia-solar/blob/main/notebooks/projeto_aplicado_IV_doc.ipynb)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

> **English summary.** Time-series analysis and forecasting of distributed solar
> generation growth in Brazil, using ANEEL's open data on micro and mini distributed
> generation. The notebook downloads the data, builds monthly national and per-state
> series, runs exploratory analysis and compares eleven forecasting models (naive
> baselines, ETS, SARIMA/SARIMAX, Prophet, a global LightGBM and a forecast combination)
> with MAE, RMSE, MAPE and MASE on a test year and a rolling origin, ending with a
> 12-month forecast for Brazil and one state per region. Applied Project IV, Data Science,
> Universidade Presbiteriana Mackenzie (2026). The documentation below is in Portuguese.
---

## Equipe

| Integrante | Matrícula |
|---|---|
| Daniel dos Santos da Silva | 10720767 |
| Enzo Ferroni | 10417100 |
| Vinícius de Souza Sabiá | 10721475 |

## Problema

A expansão da micro e minigeração distribuída (MMGD) solar no Brasil é acompanhada
de forma predominantemente descritiva e retrospectiva. As projeções setoriais
existentes são construídas em escala nacional e por cenários regulatórios, e não
fornecem previsões por unidade federativa ou por município.

> **Como modelar a evolução histórica da potência instalada e do número de
> empreendimentos de geração solar distribuída no Brasil, de modo a produzir
> previsões de curto e médio prazo em nível nacional e estadual, e a caracterizar
> as diferenças regionais desse crescimento?**

## Objetivo

Desenvolver um produto analítico de séries temporais capaz de caracterizar e prever
o crescimento da geração solar fotovoltaica distribuída no Brasil, a partir dos dados
públicos de MMGD da ANEEL, com previsões em nível nacional e estadual.

**Variável-alvo:** potência instalada acumulada (kW) e número de novas conexões
solares fotovoltaicas, agregados em periodicidade mensal a partir da data de conexão.

## ODS relacionados

<p align="left">
  <img src="figuras/sdg_08.png" width="12%"/>
  <img src="figuras/sdg_11.png" width="12%"/>
  <img src="figuras/sdg_16.png" width="12%"/>
</p>

O projeto se relaciona aos três ODS definidos para o semestre:

- **ODS 8 — Trabalho decente e crescimento econômico:** cadeia produtiva e investimentos mobilizados pelo setor solar.
- **ODS 11 — Cidades e comunidades sustentáveis:** descentralização da geração e redução da pressão sobre a infraestrutura de transmissão.
- **ODS 16 — Paz, justiça e instituições eficazes:** especificamente pelas metas **16.6** (instituições eficazes, responsáveis e transparentes) e **16.10** (acesso público à informação). O projeto se apoia integralmente em dados abertos publicados pelo regulador e converte esse acervo em evidência sobre os efeitos da Lei nº 14.300/2022, ampliando a capacidade de escrutínio público sobre uma política setorial.

## Base de dados

**Fonte principal:** [ANEEL — Relação de empreendimentos de Mini e Micro Geração Distribuída](https://dadosabertos.aneel.gov.br/dataset/relacao-de-empreendimentos-de-geracao-distribuida) (Portal de Dados Abertos)

| Item | Descrição |
|---|---|
| Natureza | Registro administrativo censitário enviado pelas distribuidoras ao regulador |
| Formatos | CSV compactado em ZIP e Apache Parquet, com dicionário de dados em PDF |
| Granularidade | Um registro por empreendimento conectado à rede |
| Cobertura | Nacional, com identificação por UF e município |
| Período | Registros a partir de dezembro de 2008 |
| Atualização | Diária, conforme metadados do portal |

**Fonte complementar:** [EPE — Painel de Dados de MMGD (PDGD)](https://dashboard.epe.gov.br/apps/pdgd/), usada para validação cruzada dos agregados.

**Limitações já identificadas:** quebras estruturais associadas à Lei nº 14.300/2022;
interrupção da atualização da base entre 23/09/2025 e 13/11/2025 pela migração do
sistema SISGD para o novo sistema de MMGD; defasagem entre data de conexão e data de
registro nos meses mais recentes.

## Solução proposta

Notebook Python executável e reprodutível, contemplando coleta, pré-processamento,
análise exploratória, modelagem e avaliação. Modelos candidatos: suavização
exponencial e ARIMA/SARIMA como referência estatística clássica, Prophet pela
robustez a mudanças de tendência, e modelos baseados em árvores como alternativa.
Avaliação por validação em janelas temporais, com métricas MAE, RMSE e MAPE.

## Pipeline da solução

A solução segue sete etapas encadeadas, da coleta dos dados da ANEEL às previsões
finais, todas executadas no mesmo notebook.

![Pipeline da solução](figuras/pipeline_solucao.png)

## Resultados

Onze modelos foram comparados nos 12 meses de teste (junho de 2025 a maio de 2026) e em uma
validação com quatro origens móveis. Depois da Lei nº 14.300/2022 a série mudou de regime e
ficou estável em 2025, e nenhum modelo superou o método ingênuo na média das origens. A
combinação de ETS e SARIMAX foi a melhor técnica.

| Modelo | RMSE médio na origem móvel (MW) | MASE |
|---|---|---|
| Ingênuo (último valor) | 135,82 | 0,82 |
| Combinação (ETS e dois SARIMAX) | 145,96 | 0,88 |
| ETS | 148,85 | 0,88 |
| SARIMA simplificado | 160,86 | 0,97 |
| Prophet | 170,63 | 1,00 |
| LightGBM global | 221,49 | 1,19 |

A previsão para junho de 2026 a maio de 2027 fica entre 9,3 e 9,7 GW de potência nova, perto
dos 8,9 GW dos 12 meses anteriores, com o total chegando a cerca de 62 GW. A análise completa,
com a previsão para uma UF de cada região, está nas seções Resultados e Discussão e Conclusão
do notebook.

![Previsão dos próximos 12 meses](figuras/resultado_previsao_final.png)

## Apresentação

Vídeo de apresentação: [assistir no YouTube](https://youtu.be/BiteUeVBeXo) ou [baixar o MP4](https://github.com/EnzoFerroni/projeto-aplicado-iv-energia-solar/releases/download/video-apresentacao/apresentacao-projeto-aplicado-iv.mp4)

## Como executar

Todo o projeto está no notebook
[`notebooks/projeto_aplicado_IV_doc.ipynb`](notebooks/projeto_aplicado_IV_doc.ipynb), do download
dos dados aos modelos. As tabelas e os gráficos já estão salvos no arquivo e podem ser vistos
direto no GitHub, sem executar nada.

Para executar, abra o notebook no Google Colab pelo link abaixo e use
*Ambiente de execução > Executar tudo*. Não é preciso instalar nada nem baixar dados à mão.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EnzoFerroni/projeto-aplicado-iv-energia-solar/blob/main/notebooks/projeto_aplicado_IV_doc.ipynb)

Na primeira célula de dados o notebook baixa a base da ANEEL (cerca de 106 MB) direto do Portal
de Dados Abertos e, em seguida, gera as séries mensais e os gráficos. A execução completa leva
poucos minutos. Como os parâmetros do ETS e do SARIMA são estimados por otimização numérica, os
erros desses modelos podem variar um pouco conforme a versão das bibliotecas instaladas no Colab.
As versões usadas nos resultados salvos aparecem na primeira célula de código. O Prophet e o
LightGBM já vêm instalados no Colab. Para rodar fora dele, instale também `prophet` e `lightgbm`.

## Estrutura do repositório

```
├── README.md
├── Cronograma.md                     # cronograma detalhado (tabelas, situação, mermaid, marcos)
├── LICENSE                           # licença MIT
├── .gitignore
├── notebooks/
│   └── projeto_aplicado_IV_doc.ipynb # documento completo do projeto (Etapas 1 a 4)
├── data/
│   ├── README.md                     # origem dos dados
│   ├── raw/                          # Parquet da ANEEL baixado pelo notebook (não versionado)
│   └── processed/                    # séries mensais do Brasil e das UFs (não versionadas)
├── docs/
│   ├── cronograma.csv                # cronograma detalhado com situação (fonte do Gantt)
│   ├── apresentacao.pptx             # slides do vídeo, com as falas nas anotações
│   └── roteiro_video.md              # roteiro do vídeo de apresentação
├── scripts/
│   ├── gerar_figuras_etapa2.py       # gera o pipeline e o Gantt
│   └── gerar_cronograma_md.py        # gera o Cronograma.md
└── figuras/
    ├── pipeline_solucao.png          # pipeline da solução (revisado na Etapa 3)
    ├── cronograma_gantt.png          # cronograma em Gantt (atualizado na Etapa 4)
    ├── eda_*.png                     # gráficos da análise exploratória (Etapa 3)
    ├── modelo_*.png                  # resíduos e previsões dos modelos base (Etapa 3)
    └── resultado_*.png               # comparação final e previsão dos próximos 12 meses (Etapa 4)
```

Os dados brutos não são versionados neste repositório, em razão do volume e da
atualização diária na fonte. Ver [`data/README.md`](data/README.md).

## Cronograma de entregas

| Etapa | Prazo | Conteúdo | Situação |
|---|---|---|---|
| 1 | 31/08/2026 | Definição do projeto, equipe, base de dados e documento inicial | Concluída |
| 2 | 28/09/2026 | Referencial teórico, pipeline da solução e cronograma | Concluída |
| 3 | 26/10/2026 | Análise exploratória, pré-processamento e modelos base (ETS e SARIMA) | Concluída |
| 4 | 30/11/2026 | Comparação de modelos, resultados e entrega final | Concluída |

O cronograma detalhado com todas as atividades está em [Cronograma.md](Cronograma.md).

## Licença

O código e a documentação deste repositório estão sob a [licença MIT](LICENSE), em nome de
Daniel dos Santos da Silva, Enzo Ferroni e Vinícius de Souza Sabiá. Os dados da ANEEL não fazem
parte do repositório e seguem os termos de uso do Portal de Dados Abertos da ANEEL.

## Referências

AGÊNCIA NACIONAL DE ENERGIA ELÉTRICA. **Micro e minigeração distribuída.** Brasília: ANEEL, 2026a. Disponível em: https://www.gov.br/aneel/pt-br/assuntos/geracao-distribuida. Acesso em: 1 set. 2026.

AGÊNCIA NACIONAL DE ENERGIA ELÉTRICA. **Relação de empreendimentos de mini e micro geração distribuída.** Brasília: Portal de Dados Abertos da ANEEL, 2026b. Disponível em: https://dadosabertos.aneel.gov.br/dataset/relacao-de-empreendimentos-de-geracao-distribuida. Acesso em: 1 set. 2026.

BASS, F. M. A new product growth for model consumer durables. **Management Science,** v. 15, n. 5, p. 215-227, 1969.

BOX, G. E. P.; COX, D. R. An analysis of transformations. **Journal of the Royal Statistical Society: Series B,** v. 26, n. 2, p. 211-252, 1964.

BRASIL. **Lei nº 14.300, de 6 de janeiro de 2022.** Institui o marco legal da microgeração e minigeração distribuída, o Sistema de Compensação de Energia Elétrica (SCEE) e o Programa de Energia Renovável Social (PERS). Brasília, DF: Presidência da República, 2022. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2019-2022/2022/lei/l14300.htm. Acesso em: 1 set. 2026.

CLEVELAND, R. B.; CLEVELAND, W. S.; McRAE, J. E.; TERPENNING, I. STL: a seasonal-trend decomposition procedure based on loess. **Journal of Official Statistics,** v. 6, n. 1, p. 3-73, 1990.

COSTA, V. B. F.; SCIANNI, L.; MIRANDA, R. C.; BONATTO, B. D. Assessment of the status and trends of photovoltaic distributed generation in Brazil: an in-depth approach based on big data processing. **Solar Energy,** v. 249, p. 694-711, 2023. DOI: 10.1016/j.solener.2022.12.018.

EMPRESA DE PESQUISA ENERGÉTICA. **Micro e minigeração distribuída & baterias atrás do medidor:** Plano Decenal de Expansão de Energia 2035. Rio de Janeiro: EPE, 2025.

EMPRESA DE PESQUISA ENERGÉTICA. **Painel de dados de micro e minigeração distribuída (PDGD).** Rio de Janeiro: EPE, 2026. Disponível em: https://dashboard.epe.gov.br/apps/pdgd/. Acesso em: 1 set. 2026.

HYNDMAN, R. J.; ATHANASOPOULOS, G. **Forecasting: principles and practice.** 3. ed. Melbourne: OTexts, 2021. Disponível em: https://otexts.com/fpp3/. Acesso em: 1 set. 2026.

MAKRIDAKIS, S.; SPILIOTIS, E.; ASSIMAKOPOULOS, V. M5 accuracy competition: results, findings, and conclusions. **International Journal of Forecasting,** v. 38, n. 4, p. 1346-1364, 2022. DOI: 10.1016/j.ijforecast.2021.11.013.

MEJDALANI, A.; LÓPEZ SOTO, D.; HALLACK, M. **The impact of net metering policy design on the adoption rate of solar photovoltaic systems:** a simulation using calibrated data from Brazil. Washington, DC: Inter-American Development Bank, 2018. (IDB Technical Note, 1593).

ORGANIZAÇÃO DAS NAÇÕES UNIDAS. **Objetivos de desenvolvimento sustentável.** Brasília: ONU Brasil, 2026. Disponível em: https://brasil.un.org/pt-br/sdgs. Acesso em: 1 set. 2026.

TAVARES, H. P.; CHRISTO, E. S. Forecasting Brazil's energy matrix evolution: a multi-method approach to evaluate alignment with SDG 7.2. **Green Energy and Environmental Technology,** 2025. DOI: 10.5772/geet20250064.

TAYLOR, S. J.; LETHAM, B. Forecasting at scale. **The American Statistician,** v. 72, n. 1, p. 37-45, 2018. DOI: 10.1080/00031305.2017.1380080.

TOKUUE, D. A. A. **Análise e aplicação de previsões de séries temporais para o crescimento da geração distribuída de energia fotovoltaica no Brasil.** 2024. Trabalho de Conclusão de Curso (Graduação em Engenharia de Produção), Universidade Federal de Santa Catarina, Florianópolis, 2024. Disponível em: https://repositorio.ufsc.br/handle/123456789/255886. Acesso em: 28 set. 2026.
