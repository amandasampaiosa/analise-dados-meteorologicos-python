# analise-dados-meteorologicos-python
Análise de dados meteorológicos de Porto Alegre (1961–2016) com leitura de CSV, estatísticas climáticas e visualização gráfica em Python.

# Análise de Dados Meteorológicos em Python

Projeto desenvolvido em Python para análise de dados climáticos históricos do município de Porto Alegre (RS), utilizando uma base de dados com registros diários entre 1961 e 2016.

## Sobre o Projeto

O sistema realiza a leitura de um arquivo CSV contendo informações meteorológicas e permite ao usuário consultar, analisar e visualizar dados climáticos por meio de um menu interativo.

Os dados analisados incluem:

- Precipitação
- Temperatura máxima
- Temperatura mínima
- Umidade relativa do ar
- Velocidade do vento

## Funcionalidades

### Visualização de dados
- Filtragem por período (mês e ano inicial/final).
- Exibição de:
  - Todos os dados;
  - Apenas precipitação;
  - Apenas temperaturas;
  - Apenas umidade e velocidade do vento.

### Análises estatísticas
- Identificação do mês/ano mais chuvoso da série histórica.
- Cálculo da média da temperatura mínima para um mês específico entre 2006 e 2016.
- Cálculo da média geral das temperaturas mínimas do período analisado.

### Visualização gráfica
- Geração de gráfico de barras com as médias de temperatura mínima do mês selecionado para os anos de 2006 a 2016.

## Tecnologias Utilizadas

- Python 3
- Manipulação de arquivos CSV
- Estruturas de dados (listas e dicionários)
- Matplotlib

## Conceitos Aplicados

- Programação estruturada
- Modularização com funções
- Tratamento e validação de dados
- Estatística descritiva
- Visualização de dados
- Manipulação de arquivos

## Como Executar

1. Certifique-se de que o arquivo CSV esteja na mesma pasta do programa.
2. Instale as dependências:

```bash
pip install matplotlib
```

3. Execute o programa:

```bash
python Dados-Logica-de-Programacao.py
```

## Objetivo Acadêmico

Projeto desenvolvido como atividade prática da disciplina de Lógica de Programação, com foco em manipulação de dados, estruturas de dados, funções, leitura de arquivos e visualização de informações em Python.

## Autora

Amanda Sampaio
