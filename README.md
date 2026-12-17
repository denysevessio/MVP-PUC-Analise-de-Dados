# MVP — Análise de Dados e Boas Práticas

**Pós-graduação:** Ciência de Dados e Analytics - PUC-Rio  
**Autora:** Denyse Vessio  
**Ano:** 2026  
**Versão:** V2.2 - 17/12/2026

## Projeto

Análise exploratória dos focos de calor na Amazônia Legal em 2025: distribuição temporal e relação entre dias sem chuva e potência radiativa do fogo (FRP).

## Objetivos

- Investigar a distribuição temporal dos focos de calor entre os estados da Amazônia Legal.
- Avaliar a associação entre o número de dias sem chuva e a potência radiativa do fogo (FRP).

## Base de dados

Os dados foram obtidos no Banco de Dados de Queimadas (BDQueimadas), disponibilizado pelo Instituto Nacional de Pesquisas Espaciais (INPE).

- **Período:** janeiro a dezembro de 2025.
- **Abrangência geográfica:** Amazônia Legal.
- **Base original:** 76.448 registros e 13 variáveis.
- **Base delimitada:** 69.958 registros do satélite AQUA_M-T.
- **Base preparada:** 69.958 registros e 14 variáveis.

Fonte: [Banco de Dados de Queimadas — INPE](https://data.inpe.br/queimadas/bdqueimadas/)

## Metodologia

- Análise exploratória de dados.
- Avaliação da qualidade e preparação dos dados.
- Estatística descritiva.
- Visualização de dados.
- Coeficiente de associação de Spearman.
- Comparação quantitativa de alternativas de modelagem.
- Análise de sensibilidade dos valores extremos da FRP.
- Validação da integridade dos dados.

### Decisões de modelagem

| **Decisão** | **Alternativas avaliadas** | **Escolha final** |
| --- | --- | --- |
| D1 - Agregação e normalização | Contagens absolutas e percentuais mensais por estado | Percentuais normalizados por estado, complementados pelas contagens absolutas |
| D2 - Discretização | Intervalos fixos e intervalos definidos por quartis | Intervalos fixos de dias sem chuva |
| D3 - Representação da FRP | Escala original e transformação logarítmica log1p | Manutenção da escala original da FRP |

As três decisões foram fundamentadas em comparações quantitativas, considerando os objetivos e as limitações do estudo.

## Principais resultados

- Aproximadamente 70,6% dos registros concentraram-se entre agosto e novembro.
- Oito dos nove estados registraram seus picos de ocorrência nesse período, enquanto Roraima apresentou seu pico em março.
- Foram analisados 65.164 registros válidos para a investigação da associação entre dias sem chuva e FRP.
- O coeficiente de Spearman (0,2064) indicou uma associação monotônica positiva de baixa magnitude.
- A mediana da FRP aumentou de 18,70 MW para 33,90 MW entre a primeira e a última faixa de dias sem chuva.
- O crescimento das medianas foi observado nos dois critérios de discretização avaliados e permaneceu após a exclusão temporária dos valores extremos na análise de sensibilidade.
- Todos os registros da base delimitada foram preservados na base preparada.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

## Reprodução da análise

O notebook pode ser executado integralmente no Google Colab. A base de dados é carregada diretamente do repositório, sem necessidade de arquivos locais ou credenciais.

- [Acessar o notebook no Google Colab](https://colab.research.google.com/drive/1wEu8cV37Da69ahRlMciszaFmQOc5t5it)
- [Visualizar o notebook no GitHub](https://github.com/denysevessio/MVP-PUC-Analise-de-Dados/blob/main/MVP_Analise_de_Dados_PUC_2026.ipynb)
- [Acessar a base de dados original](https://github.com/denysevessio/MVP-PUC-Analise-de-Dados/blob/main/bdqueimadas_2025-01-01_2025-12-31.csv)

## Fonte e dados

Os dados são de autoria do INPE - Programa Queimadas e estão disponibilizados sob a licença Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0).

O arquivo CSV original foi preservado sem alterações. Os recortes e as transformações utilizadas no estudo estão documentados no notebook.

Licença: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Considerações finais

Este projeto possui caráter acadêmico, exploratório e descritivo.

Os resultados devem ser interpretados considerando o período analisado, as limitações do sensor, a disponibilidade das informações ambientais e as diferenças regionais, sem estabelecer relações de causalidade.
