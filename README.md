# Projeto Final — Análise de Texto de Fontes Desestruturadas e Web

Repositório do projeto final da disciplina **Análise de Texto de Fontes Desestruturadas e Web** (Insper).

## Integrantes

- **João Pedro Sardou de Oliveira** — Engenharia da Computação, 6º semestre
- **Luiza Rodrigues de Campos** — Direito, 5º semestre
- **Karyne Alencar Machado** — Engenharia da Computação, 5º semestre

## Objeto de estudo

**Pergunta de pesquisa:** Quais reações adversas aparecem com maior frequência nas bulas de medicamentos, e como esse perfil varia entre diferentes classes terapêuticas?

A proposta é extrair, limpar e analisar o conteúdo textual de bulas de medicamentos (formato "bula para o paciente") para identificar padrões nos efeitos colaterais relatados, comparando três classes terapêuticas distintas.

## Origem dos dados

- **Fonte:** [Bulário Eletrônico da ANVISA](https://consultas.anvisa.gov.br/#/bulario)
- **Tipo de bula:** bula para o paciente (PDF)
- **Coleta:** download manual dos PDFs, com curadoria por princípio ativo (10 princípios ativos distintos por classe).

### Classes terapêuticas analisadas

| Classe | Responsável pela coleta |
|---|---|
| Analgésicos / anti-inflamatórios | Luiza Rodrigues |
| Antibióticos | Karyne Alencar |
| Anti-hipertensivos | João Pedro Sardou |

Total previsto: **30 bulas** (3 classes × 10 medicamentos).

## Metodologia

1. **Coleta** — download manual dos PDFs no Bulário da ANVISA, organizados por classe.
2. **Extração** — Ainda não estudado como será aplicada.
3. **Limpeza** — Ainda não estudado como será aplicada.
4. **Análise** — Ainda não estudado como será aplicada.
5. **Relatório** — Jupyter Notebook autoexplicativo em `notebooks/projeto_final_bulas.ipynb`.

## Estrutura do repositório

```
projeto-final-webscraping/
├── data/
│   ├── raw_pdfs/              # PDFs originais das bulas
│   │   ├── analgesicos/
│   │   ├── antibioticos/
│   │   └── anti_hipertensivos/
│   └── processed/             # textos extraídos e dados estruturados
├── notebooks/
│   └── projeto_final_bulas.ipynb
├── outputs/
│   └── graficos/              # figuras geradas pela análise
├── scripts/                   # scripts auxiliares de extração/limpeza
├── planilha_bulas.csv         # índice: medicamento, classe, princípio ativo, fonte
├── requirements.txt
├── .gitignore
└── README.md
```

### Padrão de nomenclatura dos PDFs

`{nome_medicamenteo}_{Classe Terapêutica}.pdf` — exemplo: `	losartana_potássica_anti-hipertensivos.pdf`.

## Como reproduzir

```bash
python3 -m venv .venv # Criação do ambiente virtual  
source .venv/bin/activate # Ativando o ambiente virtual
pip install -r requirements.txt # Baixando as bibliotecas do projeto
jupyter notebook notebooks/projeto_final_bulas.ipynb # Código do projeto
```
