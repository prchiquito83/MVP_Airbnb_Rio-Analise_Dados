# MVP | Análise de Dados e Boas Práticas com Google Colab

PUC-RIO - Ciência de Dados & Analytics
------------------------------
Link Direto para o Arquivo Compartilhado no GoogleDrive: 
https://colab.research.google.com/drive/1MdfFR9JSlzulY4RgG8tUmD9vo5aPUcnQ?usp=sharing
-----------------------------


## Precificação de diárias e concentração da oferta no Airbnb do Rio de Janeiro

Projeto acadêmico de análise exploratória de dados desenvolvido em **Python**, no **Google Colab**, a partir de anúncios de hospedagem de curta temporada no Rio de Janeiro. O MVP combina estatística descritiva, visualização, testes não paramétricos e análise de sensibilidade, com foco em **reprodutibilidade e boas práticas de tratamento de dados**.

**Autor:** Paulo Roberto Chiquito  
**Versão do estudo:** 20/12/2026 (v3.8)  
**Fonte:** [Inside Airbnb — Get the Data](https://insideairbnb.com/get-the-data/)  
**Unidade de análise principal:** anúncio de hospedagem

## 1. Objetivos e perguntas

O trabalho investiga duas frentes:

**Problema A — Precificação e assimetria das diárias**
- **H1:** imóveis inteiros (*Entire home/apt*) na Zona Sul apresentam diárias medianas superiores às de outros tipos e regiões?
- **H2:** a distribuição de preços varia conforme a estadia mínima exigida?

**Problema B — Concentração da oferta e disponibilidade**
- **H3:** anúncios de multi-anfitriões apresentam maior disponibilidade anual que os de anfitriões com um único anúncio?
- **H4:** bairros com mais anúncios apresentam maior participação de multi-anfitriões?

O estudo é **descritivo e comparativo**. Não treina modelos preditivos e não estabelece relações causais.

## 2. Base de dados

Foi utilizado o arquivo de resumo `listings.csv` do Rio de Janeiro, obtido do Inside Airbnb em **07/12/2026**.

| Característica | Valor |
|---|---:|
| Anúncios | 48.247 |
| Colunas originais | 19 |
| Anfitriões distintos | 26.869 |
| Bairros | 156 |
| Anúncios sem preço | 4.100 (8,5%) |
| Anúncios com preço válido | 44.147 |

Variáveis principais: `price`, `minimum_nights`, `room_type`, `neighbourhood`, `host_id`, `calculated_host_listings_count`, `availability_365`, `number_of_reviews_ltm`.

**Atenção:** `price` representa a tarifa anunciada, não o valor efetivamente pago. A moeda BRL é presumida pelo contexto da fonte. `availability_365` representa dias abertos no calendário e **não** taxa de ocupação. O recorte é transversal, não uma série temporal.

## 3. Ferramentas e métodos

- **Ambiente:** Google Colab. Python 3.13.18 no ambiente.
- **Bibliotecas:** pandas, NumPy, Matplotlib, Seaborn, SciPy e IPython.
- **Exploração:** estatísticas descritivas, frequências, quantis, histogramas, boxplots e escala `log10`.
- **Comparações:** medianas, bootstrap com IC95%, Mann-Whitney U e Kruskal-Wallis.
- **Associação:** correlação de Spearman e teste qui-quadrado.
- **Concentração:** curva de Lorenz e índice de Gini.
- **Robustez:** comparação de tratamentos de ausências, outliers, cortes de estadia e unidades de análise.

## 4. Principais resultados

| Hipótese | Resultado | Evidência resumida |
|---|---|---|
| H1 | Sustentada em termos de mediana | Imóveis inteiros na Zona Sul: **R$ 540**, contra **R$ 407** para imóveis inteiros em outros bairros. |
| H2 | Sustentada de forma modesta | Estadia mínima ≥ 3 noites: **R$ 550** versus **R$ 430** para 1–2 noites; diferença **R$ 120** (IC95%: R$ 110–133). |
| H3 | Não sustentada | Mediana de disponibilidade de **179 dias** tanto para multi-anfitriões quanto para anfitriões únicos. |
| H4 | Parcialmente sustentada | Correlação por bairro fraca: **Spearman ρ = 0,29; p = 0,075** (39 bairros com ≥ 100 anúncios). |

Outros achados:

- O preço apresenta **mediana de R$ 450** e **média de R$ 860,75**, evidenciando forte assimetria à direita.
- **57,6% dos anúncios** pertencem a anfitriões com mais de um anúncio, embora estes representem **23,9% dos anfitriões**.
- O índice de **Gini da distribuição de anúncios entre anfitriões é 0,40**.
- As medianas por estadia mínima (1, 2, 3–6, 7–29 e ≥ 30 noites) são, respectivamente, **R$ 417, R$ 447, R$ 537, R$ 733 e R$ 568**. A relação não é monotônica.

**Interpretação:** p-valores muito baixos em bases grandes não implicam efeitos economicamente relevantes. Por isso, a análise prioriza diferenças de medianas, intervalos de confiança e tamanhos de efeito.

## 5. Decisões de pré-processamento e boas práticas

1. **Preservação dos dados brutos:** `df_raw` é mantido sem alterações; transformações são feitas em `df` ou visões derivadas.
2. **Preços ausentes:** excluídos somente das análises que dependem de `price`, sem imputação na análise principal.
3. **Valores extremos:** preservados e sinalizados; a mediana e a escala logarítmica reduzem distorções interpretativas.
4. **Estadia mínima:** cinco faixas descritivas e comparação principal entre 1–2 e ≥ 3 noites, com testes de sensibilidade para cortes em 7 e 30 noites.
5. **Multi-anfitrião:** definido como `calculated_host_listings_count > 1`, com verificação por `host_id`.
6. **Disponibilidade zero:** mantida na análise principal e examinada separadamente em análise de sensibilidade.
7. **Bairros pequenos:** limiar principal de 100 anúncios para a correlação por bairro, com avaliação de limiares alternativos.
8. **Integridade:** checagens de identificadores únicos, índices, consistência de colunas e contagens por anfitrião.

Como não há treinamento de modelo, não se aplica divisão treino/teste. Uma evolução preditiva deveria separar dados por `host_id` antes de ajustar transformações ou modelos, para reduzir vazamento entre anúncios de um mesmo anfitrião.

## 6. Como reproduzir no Google Colab

1A. Acesse diretamente o link compartilhado no GoogleDrive - https://colab.research.google.com/drive/1MdfFR9JSlzulY4RgG8tUmD9vo5aPUcnQ?usp=sharing
2A. Execute as células **em ordem**, de cima para baixo, em **Ambiente de execução > Executar tudo**.

ou

1B. Acesse 0 [Google Colab](https://colab.research.google.com/).
2B. Abra o notebook `.ipynb` deste repositório pelo menu **Arquivo > Abrir notebook > GitHub**, ou faça upload do arquivo.
3B. Verifique se a célula de carregamento de `listings.csv` aponta para a versão desejada do dataset. O estudo utiliza um commit fixo do repositório para preservar a versão analisada.
4B. Execute as células **em ordem**, de cima para baixo, em **Ambiente de execução > Executar tudo**.
5B. Confira a dimensão esperada dos dados brutos: **(48247, 19)**. Uma coleta diferente pode alterar os resultados.
6B. Revise as tabelas e figuras das seções 4 e 5, seguidas das conclusões da seção 6.

O notebook registra as versões das bibliotecas. Caso o ambiente do Colab seja atualizado, diferenças pontuais de apresentação ou resultados numéricos podem ocorrer.

## 7. Limitações

- Não há variáveis detalhadas de capacidade, quartos, comodidades ou qualidade dos imóveis para controlar diferenças de composição.
- Anúncios do mesmo anfitrião podem ser correlacionados; os intervalos bootstrap por anúncio podem ser otimistas.
- Disponibilidade não equivale a ocupação ou receita.
- Preços ausentes e tarifas extremas podem introduzir vieses que o arquivo não permite resolver.
- A classificação de multi-anfitrião não identifica empresas que operam várias contas.
- Resultados descrevem a fotografia do dataset e não devem ser extrapolados automaticamente para outros períodos.

## 8. Próximos passos

- Incorporar dados detalhados do Inside Airbnb (capacidade, quartos e comodidades).
- Estimar intervalos por **bootstrap agrupado por anfitrião**.
- Comparar diferentes coletas para investigar mudanças ao longo do tempo.
- Explorar regressão de `log10(price)` com validação agrupada por `host_id`, em um projeto posterior.

## 9. Fonte

**Dados:** [Inside Airbnb — Get the Data](https://insideairbnb.com/get-the-data/), Rio de Janeiro, Brasil. A fonte informa disponibilização sob **Creative Commons Attribution 4.0 (CC BY 4.0)**. Favor manter o crédito ao Inside Airbnb ao reutilizar os dados. Consulte também os termos aplicáveis ao repositório e ao código antes de redistribuí-los.

---

**Autor:** Paulo Roberto Chiquito  
**Projeto:** MVP — Análise de Dados e Boas Práticas | Google Colab | 2026
