# O que define o preço do aluguel? Análise de 10 mil imóveis em 5 cidades brasileiras

> 🚧 Projeto em andamento. Entrega prevista para 20/12/2026.

## 📌 Visão Geral
Este projeto visa entender o que realmente define o valor do aluguel residencial e identificar imóveis caros ou baratos para o que oferecem. Utilizamos estatística descritiva, análise exploratória univariada e bivariada e um índice de custo-benefício por quintis para testar com dados as crenças que o mercado imobiliário repete sobre preço.

## 💼 Entendimento do Negócio
Corretores, imobiliárias e investidores precisam precificar imóveis todos os dias. Um aluguel acima do mercado fica parado e gera vacância. Um abaixo do mercado deixa dinheiro na mesa. Mesmo assim, boa parte da precificação ainda é feita "no feeling". Este projeto é feito por quem trabalhou 8 anos no mercado imobiliário, 6 como corretor e 2 como broker, e quer trocar o feeling por evidência.

**Tipos de Análise Realizados:**
- Análise exploratória e qualidade dos dados
- Análise univariada (distribuição, média × mediana, outliers)
- Análise bivariada (correlação, comparação entre grupos e cidades)
- Índice de custo-benefício por quintis

**Principais Indicadores Chave de Desempenho:**
- Aluguel mediano
- Aluguel por m²
- Custo total mensal (aluguel + condomínio + IPTU + seguro)

## 📊 Análise do Modelo Atual
Hoje, o preço do aluguel costuma ser definido por comparação informal com imóveis parecidos e por crenças do mercado: "mobiliado vale mais", "andar alto vale mais", "aceitar pet derruba o preço". Essas regras raramente são testadas. A análise propõe medir o peso real de cada característica e separar o que é fato do que é mito.

## 🛠 Pré-processamento
Utilizamos pandas para limpar e padronizar os dados, registrando cada decisão no notebook para garantir reprodutibilidade.

_Considerações Importantes:_
1. Os dados são anúncios públicos de 2020, coletados por raspagem: o projeto mostra a estrutura do mercado, não os preços atuais.
2. Os valores estão em reais (R$) e são preços anunciados, não preços de contrato fechado.
3. Muitos campos usam zero no lugar de informação ausente (andar, condomínio e IPTU).

_Etapas do Pré-processamento:_
1. Padronização dos nomes das colunas
2. Tratamento de valores impossíveis (ex.: condomínio de R$ 1.117.000, área de 46.335 m² num apartamento)
3. Tratamento de outliers por IQR e z-score, classificando cada caso como erro, imóvel raro legítimo ou outro tipo de imóvel
4. Análise de duplicados
5. Criação de variáveis novas (aluguel/m², custo total/m², faixa de andar)

## 📐 Métodos de Análise
Utilizamos estatística descritiva (média, mediana, desvio padrão e quartis), histogramas, boxplots, correlação de Pearson e Spearman e comparação de medianas entre grupos. Cada hipótese do mercado é testada com um gráfico e uma conclusão em linguagem de negócio.

## 📈 Insights e Conclusões
_Resultados iniciais (primeira olhada nos dados):_
- A média do aluguel (R$ 3.896) é 46% maior que a mediana (R$ 2.661): poucos imóveis muito caros puxam a média para cima. Para falar do imóvel típico, a mediana é o número certo.
- São Paulo concentra 55% dos anúncios, por isso as comparações são feitas dentro de cada cidade.
- A base tem valores impossíveis que precisam ser tratados antes de qualquer conclusão.

## 📜 Estrutura do Projeto
```
├── README.md
├── data
│ ├── processed
│ └── raw
├── notebooks
├── reports
│ └── figures
└── requirements.txt
```

## 🚧 Próximos Passos
- Limpeza e tratamento de outliers
- Teste de 10 hipóteses do mercado imobiliário
- Índice de custo-benefício por quintis e lista de imóveis subprecificados por cidade
- Apresentação de negócio (template da pós) em `reports/`

## 📂 Dados
[Brazilian Houses to Rent](https://www.kaggle.com/datasets/rubenssjr/brasilian-houses-to-rent) (Kaggle, rubenssjr), baixados via OpenML (id 42688). 10.692 anúncios em 5 cidades.

## 👤 Autor
Rainadson — [Linkedin](https://www.linkedin.com/in/rainadsonangelo/)

