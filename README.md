# Análise de Redes Complexas: Repasses do Ministério do Turismo (SICONV)
Este projeto aplica conceitos de Ciência de Dados e Redes Complexas para auditar a distribuição de recursos públicos no estado da Bahia, utilizando a plataforma KNIME. Análise de Redes Complexas: Auditoria de Repasses (SICONV/MTur - BA)

#Este projeto foi desenvolvido como parte da disciplina de **Introdução à Ciência de Dados - Redes Complexas**, focando na identificação de anomalias em sistemas de repasses públicos, de forma autônoma pela aluna.

🔎 Achados e Anomalias
Através da visualização no Network Viewer e análise estatística, foram identificadas:

Assimetria de Hubs: O município de Mata de São João atua como um "Super-Nó", recebendo R$ 33 milhões, volume superior à capital Salvador, apesar de sua reduzida densidade populacional.

Desvio de Finalidade: Análise textual revelou que recursos do Turismo estão sendo drenados à pavimentação de rodovias municipais (obras de infraestrutura pesada), caracterizando um fluxo de rede incoerente com o nó central.

Inconsistências de Controle: Presença de arestas com dados nulos (?), incluindo repasses milionários sem data de assinatura, evidenciando fragilidades na integridade dos dados governamentais.

📁 Arquivos no Repositório
network.knwf: Fluxo completo do KNIME com os nós de análise de rede.

Repasses Verbas Ministério do Turismo.png: Gráfico de barras demonstrando a disparidade de valores entre municípios.

Repasses Verbas Ministerio do Turismo 1.png: Visualização da topologia da rede e suas conexões.


## 🕸️ Modelagem do Sistema Complexo
#Seguindo as características de sistemas interdependentes, modelamos os dados do SICONV como um **Grafo Dirigido e Pesado**:
* **Nós (Vértices):** O Ministério do Turismo e os Municípios proponentes.
* **Arestas (Links):** Convênios celebrados entre as partes.
* **Atributo de Peso:** Valor total do repasse (`Vl_Repasse`).

## 🕵️‍♀️ Identificação de Anomalias e "Hubs" Inesperados
#A visualização através do nó **Network Viewer** permitiu identificar comportamentos emergentes na rede:

* **Anomalia de Mata de São João:** Identificada como um nó de altíssima relevância financeira (R$ 33 milhões), superando a capital Salvador, o que configura uma assimetria em relação à sua escala populacional (44.839 habitantes em 2024).
* **Desvio de Finalidade (Incoerência de Fluxo):** A análise das arestas revelou que o capital está sendo drenado para **pavimentação de rodovias municipais** através do Ministério do Turismo, um desvio de objeto em relação à competência técnica da pasta.
* **Fragilidade de Controle:** Presença de "dados lixo" e interrogações (`?`) em campos críticos como datas de assinatura e aditivos, dificultando o rastreio do ciclo de vida dos contratos.

## 🛠️ Tecnologias Utilizadas
* **KNIME Analytics Platform:** Modelagem via `Object Inserter` e `Network Viewer`.
**Análise de Grafos:** Conceitos de graus de nós, pesos e modelagem de redes complexas.

---
🛠️ Tecnologias e Metodologia

Ferramenta: KNIME Analytics Platform.

Técnicas: Filtragem por Wildcards (*MATA*), limpeza de valores ausentes (Missing Value) e visualização de topologia de rede em Grid.

Análise realizada por Fabiola Nunes Salgueiro para o portfólio de Introdução à Ciência de Dados - Redes Complexas.

Como usar agora:

No seu CMD, digite notepad README.md.

Cole o texto acima.

Salve e feche.

Rode os comandos:

git add .

git commit -m "Texto final do README com dados reais"

git push
