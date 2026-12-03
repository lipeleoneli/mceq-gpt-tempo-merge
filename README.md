# Assistência do GPT e tempo até o merge de pull requests

Projeto Final de MCEQ 12576 (PUC-Campinas, 2º semestre de 2026). Equipe: Rafael Roveri Pires e Felipe Nonato Leoneli.

## Pergunta

Em projetos open source no GitHub, pull requests em que os desenvolvedores usaram assistência do GPT têm menor tempo até o merge do que pull requests sem essa assistência?

- H0: μA = μB. H1 (unilateral): μA < μB. A = PRs com GPT, B = PRs sem GPT.
- Estudo observacional: os resultados indicam associação, não causa.
- Protocolo em [`protocolo/protocolo.pdf`](protocolo/protocolo.pdf): redigido em 26/11/2026, depois da análise. Documenta o plano executado no notebook; não é um pré-registro.

## Dados

- Fonte: Collante et al., "The Impact of Large Language Models (LLMs) on Code Review Process", arXiv 2508.11034 (v2), https://arxiv.org/abs/2508.11034
- Arquivo: `R/RQ1/at_resolution.csv` do repositório https://github.com/acollant/GPT-Assistance-PR
- Versão: commit `72df511069ee0255c44460839de55b69c9a5549a`
- SHA-256 do arquivo: `a002720ff6c8ce8bd4a42e4ea94214deead2d0bd101c62b08bdc012f68b24610`
- Data de acesso: 25/11/2026
- Licença: o repositório de origem não declara licença. Por isso o CSV não é redistribuído aqui: o notebook o baixa da fonte original, no commit fixado.

## Como reexecutar

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace analise.ipynb
```

Também funciona no Google Colab: abra o `analise.ipynb` e use "Executar tudo".

O notebook:

1. baixa os dados brutos para `dados/brutos/` e confere o SHA-256 do arquivo;
2. aplica a limpeza do protocolo e grava `dados/limpos/prs_limpos.csv`;
3. gera a estatística descritiva e a figura `figuras/boxplot_tempo_merge.png`;
4. roda o teste confirmatório (Mann-Whitney U unilateral, α = 0,05), o Cliff's delta e o IC de 95% por bootstrap (semente 2026);
5. roda a análise de sensibilidade (Welch sobre log(1 + horas));
6. roda a análise exploratória E1 (projeto como unidade de análise), fora do protocolo;
7. roda a análise exploratória E2 (6 subgrupos: commits, arquivos alterados e idade do projeto, divididos na mediana), com correção de Holm, e gera as figuras `figuras/efeito_subgrupos.png` e `figuras/boxplot_subgrupos.png`;
8. grava os números em `resultados/resultados.json`, a Tabela 1 em `resultados/tabela1_descritiva.csv` e a Tabela 2 em `resultados/subgrupos_E2.csv`.

Os números do artigo são os que o notebook imprime e grava em `resultados/`.

## Decisões técnicas

1. **Limpeza:** remove apenas tempo ausente ou negativo, `is_gpt` fora de {0, 1} e PRs duplicados (mesmo projeto e número). Nenhum registro se enquadrou; os 2.404 PRs foram mantidos. Nenhum outlier é removido.
2. **Teste confirmatório:** Mann-Whitney U unilateral (H1: tempos com GPT tendem a ser menores), α = 0,05, porque o tempo até o merge é muito assimétrico. Efeito: Cliff's delta e diferença de medianas com IC de 95% por bootstrap (10.000 reamostragens, semente 2026).
3. **Sensibilidade:** teste t de Welch unilateral sobre log(1 + horas), com d de Cohen.
4. **Exploratórias (fora do protocolo):** E1 usa a mediana por projeto como unidade, porque PRs do mesmo projeto não são independentes. E2 repete o Mann-Whitney em 6 subgrupos (corte na mediana da amostra inteira, n ≥ 30 por grupo) e ajusta os 6 p-valores por Holm.
5. **Contagem de testes inferenciais:** 9 (2 previstos e 7 exploratórios).

## Estrutura

```
analise.ipynb                      análise completa, do dado bruto aos números do artigo
requirements.txt                   bibliotecas
protocolo/                         protocolo de 1 página (registro retrospectivo), docx e pdf
artigo/                            artigo no template ACM
figuras/boxplot_tempo_merge.png    Figura 1 do artigo (gerada pelo notebook)
figuras/efeito_subgrupos.png       Figura 2 do artigo: diferença de medianas por subgrupo (E2)
figuras/boxplot_subgrupos.png      Figura 3 do artigo: boxplots por subgrupo (E2)
resultados/                        testes, efeitos, ICs e Tabelas 1 e 2 (gerados pelo notebook)
dados/brutos/                      criado pelo notebook (download, não versionado)
dados/limpos/                      criado pelo notebook (não versionado)
```
