# Análise Exploratória do Processo de Recrutamento (RH)

Projeto de **People Analytics** desenvolvido em Python para analisar um processo seletivo a partir de três bases: **candidatos**, **vagas** e **processo seletivo**.

A análise busca responder perguntas relevantes para o RH, como:

- quais fontes de recrutamento apresentam melhor conversão;
- onde candidatos são perdidos ao longo do funil;
- quanto tempo leva para realizar uma contratação;
- quais áreas e perfis de vaga apresentam maiores dificuldades;
- como os dados de escolaridade e gênero variam entre as áreas.

> Os dados utilizados são fictícios e foram criados exclusivamente para fins de estudo.

## Objetivos

- Identificar padrões e oportunidades no processo de recrutamento.
- Analisar conversão, tempo de contratação e distribuição das vagas.
- Explorar indicadores de diversidade e perfil dos candidatos.
- Transformar os dados em conclusões e recomendações práticas para o RH.

## Ferramentas

- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- Jupyter Notebook / Google Colab

## Etapas do projeto

1. **Estrutura dos dados:** análise de `shape`, `info`, `describe` e `head` de cada tabela.
2. **Qualidade dos dados:** identificação de valores nulos, duplicidades, categorias com grafias diferentes e outliers.
3. **Limpeza e padronização:**
   - padronização de grafias para fonte de recrutamento e gênero;
   - remoção de registros duplicados;
   - tratamento de idades fora do esperado e de salário discrepante;
   - preenchimento de valores ausentes com mediana ou "Não informado".
4. **Análise exploratória:** investigação de 10 perguntas de negócio relacionadas ao recrutamento.
5. **Visualização:** criação de gráficos de barras e demais visualizações com Seaborn e Matplotlib.

## Perguntas respondidas

| # | Pergunta | Principais resultados |
|---|----------|------------------------|
| 5.1 | Quais fontes geram melhores candidatos? | LinkedIn lidera a conversão, com 16,79%, mas a diferença entre as fontes é pequena. |
| 5.2 | Qual é o funil do processo seletivo? | Há uma distribuição equilibrada entre as etapas. |
| 5.3 | Quanto tempo leva para contratar? | A média observada foi de 24 dias. |
| 5.4 | Quais áreas têm mais dificuldade para preencher vagas? | Operações e Marketing apresentam as menores taxas de conversão, cerca de 14%. |
| 5.5 | Como as vagas se distribuem por área e senioridade? | As vagas de nível Júnior concentram a maior parte das oportunidades. |
| 5.6 | Qual o salário médio por área? | Financeiro possui a maior média salarial; Marketing, a menor. |
| 5.7 | Quais gestores têm mais vagas abertas? | Um gestor concentra 10 das 25 vagas analisadas. |
| 5.8 | Qual o perfil de escolaridade por área? | Consulte o notebook para detalhes por área. |
| 5.9 | Como está a diversidade de gênero por área? | Consulte o notebook para a distribuição por área. |
| 5.10 | De onde vêm os candidatos? | A maioria está concentrada na região metropolitana e na Baixada Fluminense. |

## Estrutura do repositório

```text
.
├── 01_analise_exploratoria.ipynb   # Notebook com a análise completa
└── README.md                        # Documentação do projeto
```

## Como executar

### No Google Colab

1. Abra o arquivo `01_analise_exploratoria.ipynb` no Google Colab.
2. Ajuste o caminho dos arquivos CSV: `candidatos.csv`, `vagas.csv` e `processo_seletivo.csv`.
3. Execute todas as células em ordem.

### Localmente

```bash
# Clone o repositório
git clone https://github.com/karlaaasp/analise-recrutamento-rh.git
cd analise-recrutamento-rh

# Instale as bibliotecas necessárias
pip install pandas numpy matplotlib seaborn jupyter

# Inicie o Jupyter Notebook
jupyter notebook
```

Abra o notebook e execute as células em sequência.

## Próximos passos

- Criar um dashboard com os principais indicadores de recrutamento.
- Cruzar a origem geográfica dos candidatos com dados de turnover.
- Acompanhar indicadores de conversão por período.
- Ampliar a análise de diversidade e equidade.
- Avaliar relações entre qualidade da contratação e tempo no processo.

## Autora

**Karla Santos Pereira** · [GitHub](https://github.com/karlaaasp)
