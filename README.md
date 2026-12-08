# Projeto Prático II – CSI605 (UFOP 2026/2) – Grupo 6

**Novo CAGED – Classificação:** prever se uma movimentação de emprego formal é **admissão** ou **desligamento**,
usando características do trabalhador, da ocupação, do setor e do município.

**Integrantes:** Kaiky Linhares Emilio (24.1.8154) · Tobias Agnaldo Ferraz (21.1.8016)
**Disciplina:** CSI605 – Sistemas de Apoio à Decisão · Prof. Fernando Bernardes de Oliveira

## Vídeo da apresentação

Link: <https://drive.google.com/file/d/12XaVTdJZdo_ykFcn1FYoqvmGeJkwYFp5/view?usp=sharing>

## Conteúdo

| Arquivo | O que é |
|---|---|
| `projeto_caged_classificacao.ipynb` | Notebook completo, já executado (código, gráficos, resultados e conclusões) |
| `projeto_caged_classificacao.html` | O mesmo notebook em HTML, para abrir no navegador sem Python |
| `dados/fato_movimentacao_ba_202608_202608.csv.gz` | Base usada nos resultados: 176.743 movimentações da Bahia, ago/2026 |
| `dados/CAGEDMOV202608_primeiras_1000_linhas.txt` | 1.000 linhas do arquivo oficial bruto (layout original de 28 colunas) |
| `requirements.txt` | Bibliotecas Python necessárias |
| `apresentacao/Slides_Grupo6_NovoCAGED.pdf` | Slides usados no vídeo |
| `apresentacao/Roteiro_apresentacao_Grupo6.pdf` | Roteiro de fala da apresentação |

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook projeto_caged_classificacao.ipynb
```

Depois, use **Kernel › Restart & Run All**. A execução leva cerca de 2 minutos.

## Usar o arquivo oficial do Novo CAGED (opcional)

1. Abra no Explorador de Arquivos do Windows (ou no FileZilla) o endereço
   `ftp://ftp.mtps.gov.br/pdet/microdados/NOVO CAGED/2026/202608/`.
   O FTP costuma responder apenas a acessos feitos do Brasil.
2. Baixe `CAGEDMOV202608.7z` (~55 MB) e extraia com o 7-Zip, gerando `CAGEDMOV202608.txt` (~465 MB).
3. Coloque o `.txt` (ou o `.7z`) na pasta `dados/`.
4. No notebook, ajuste `UF_FILTRO` (31 = MG, 29 = BA, 35 = SP) e rode tudo de novo.

Quando o arquivo oficial está na pasta, o notebook o usa no lugar da base alternativa.
O dicionário de dados (`Layout Novo Caged Movimentação.xlsx`) fica na mesma pasta do FTP.

## Fontes

- Ministério do Trabalho e Emprego – PDET, Microdados do Novo CAGED (CAGEDMOV202608).
- A base da Bahia (`fato_movimentacao_ba_...csv.gz`) e a amostra de 1.000 linhas foram extraídas do mesmo
  arquivo oficial pelo projeto público <https://github.com/LuccaBN/caged-equidade>, que padronizou os nomes das colunas
  e invalidou salários fora da faixa de 0,3 a 150 salários mínimos.

## Resultado principal (Bahia, ago/2026)

| Modelo | Acurácia | AUC |
|---|---|---|
| Gradient Boosting (melhor) | 0,602 | 0,648 |
| Linha de base (sempre “admissão”) | 0,533 | 0,500 |

Não é possível classificar com boa precisão: os perfis de quem é admitido e de quem é desligado são muito parecidos,
o que indica alta rotatividade. Salário, município, ocupação e setor são os atributos com mais sinal.
