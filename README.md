# GeoFloresta-AM: Análise Espacial de Focos de Queimadas no Amazonas (Agosto/2026)

Projeto de Geoprocessamento e Ciência de Dados Espaciais focado na validação territorial, análise estatística municipal e cartografia temática de densidade dos focos de calor registrados no estado do Amazonas durante o pico da estação seca de agosto de 2026.

---

## Mapa Temático de Densidade

![Mapa de Focos de Queimadas no Amazonas](Mapa_queimadas_AM.png)

---

## Principais Resultados (Análise Espacial)

* **Total de Focos Validados:** **89.044 focos de calor** confirmados dentro dos limites oficiais dos 62 municípios do Amazonas (após cruzamento espacial entre a base do INPE e a malha territorial do IBGE).
* **Concentração Geográfica:** A distribuição não é homogénea, apresentando forte concentração na porção **sul e sudeste** do estado — área de transição com o Arco do Desmatamento e ao longo dos principais eixos rodoviários (BR-230/Transamazônica e BR-319) e calhas fluviais.
* **Epicentros de Densidade:** Municípios como **Apuí**, **Lábrea**, **Novo Aripuanã** e **Manicoré** concentram os principais núcleos de alta densidade de calor.

---

## Catálogo de Dados

| Conjunto de Dados | Ficheiro no Repositório | Fonte Oficial | Período / Ano | Formato e CRS | Variáveis Principais | Tratamento Realizado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Focos de Calor (Brasil)** | `focos_mensal_queimadas_BR.csv` | INPE (BDQueimadas) | Agosto/2026 | CSV (WGS 84 / EPSG:4326) | `lat`, `lon`, `data_hora_gmt`, `satelite`, `municipio`, `estado`, `bioma`, `frp` | Conversão tabular para geometria espacial via GeoPandas e filtragem territorial. |
| **Malha Estadual (UFs)** | `BR_UF_2025.zip` / `AM_UF_2025` | IBGE (Malha Territorial) | 2025 | Shapefile (SIRGAS 2000 / EPSG:4674) | `CD_UF`, `NM_UF`, `SIGLA_UF`, `AREA_KM2`, `geometry` | Recorte do polígono do Amazonas e harmonização de CRS. |
| **Malha Municipal (AM)** | `AM_Municipios_2022.zip` | IBGE (Malha Municipal) | 2022 | Shapefile (SIRGAS 2000 / EPSG:4674) | `CD_MUN`, `NM_MUN`, `SIGLA_UF`, `AREA_KM2`, `geometry` | Junção espacial (*spatial join*) para atribuição municipal dos 89.044 focos. |
| **Focos Validados (AM)** | `focos_queimadas_AM_validados_ibge.gpkg` | Elaboração Própria | Agosto/2026 | GeoPackage (EPSG:4674 e UTM 20S) | Atributos INPE + código e nome oficial do município (`NM_MUN`) | Base tratada utilizada para análise exploratória e mapa de calor no QGIS. |

---

## Ferramentas e Tecnologias Utilizadas

* **Python (Jupyter Notebook):** `Pandas`, `GeoPandas`, `Matplotlib` para ETL espacial, validação topológica e agregação municipal (`01_analise_focos_AM.ipynb`).
* **QGIS:** Modelagem de densidade por estimativa de Kernel (Mapa de Calor) e composição cartográfica final (`projeto_mentoria.qgz`).
* **Git & GitHub:** Controle de versão e documentação técnica do projeto.

---

**Elaboração:** Pâmela Lucena