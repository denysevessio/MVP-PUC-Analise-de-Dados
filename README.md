# MVP — Análise de Dados e Boas Práticas

**Pós-graduação:** Ciência de Dados e Analytics — PUC-Rio  
**Autora:** Denyse Vessio  
**Ano:** 2026

## Projeto

Análise exploratória dos focos de calor na Amazônia Legal em 2025: distribuição temporal e relação entre dias sem chuva e potência radiativa do fogo (FRP).

## Objetivos

- Investigar a distribuição temporal dos focos de calor entre os estados da Amazônia Legal.
- Avaliar a associação entre o número de dias sem chuva e a potência radiativa do fogo (FRP).

## Base de dados

Os dados foram obtidos no Banco de Dados de Queimadas (BDQueimadas), disponibilizado pelo Instituto Nacional de Pesquisas Espaciais (INPE).

- Período: janeiro a dezembro de 2025.
- Base original: 76.448 registros e 13 variáveis.
- Base delimitada: 69.958 registros do satélite AQUA_M-T.
- Base preparada: 69.958 registros e 14 variáveis.

Fonte: https://data.inpe.br/queimadas/bdqueimadas/

## Metodologia

- Análise exploratória de dados.
- Estatística descritiva.
- Visualização de dados.
- Coeficiente de associação de Spearman.
- Comparação de alternativas de pré-processamento.
- Validação da integridade dos dados.

## Principais resultados

- Aproximadamente 70,6% dos focos foram registrados entre agosto e novembro.
- Foram identificadas diferenças na distribuição temporal entre os estados.
- O coeficiente de Spearman (0,2064) indicou uma associação monotônica positiva de baixa magnitude entre dias sem chuva e FRP.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

## Reprodução da análise

O notebook pode ser executado integralmente no Google Colab. O carregamento da base de dados é realizado diretamente pelo repositório, sem necessidade de arquivos locais ou credenciais.

[Acessar o notebook no Google Colab](https://colab.research.google.com/drive/12nFKrjV-zunyeSU_1e_EKieEkgxEOcuW?usp=sharing)

## Fonte e licença dos dados

Os dados são de autoria do INPE — Programa Queimadas e estão disponibilizados sob a licença Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0).

O arquivo CSV original foi preservado sem alterações. As transformações e os recortes utilizados no estudo estão documentados no notebook.

Licença: https://creativecommons.org/licenses/by-sa/4.0/

## Considerações finais

Este projeto possui finalidade acadêmica, exploratória e descritiva. Os resultados não estabelecem relações de causalidade.
