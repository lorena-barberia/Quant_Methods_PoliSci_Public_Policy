# Métodos Quantitativos Aplicados à Ciência Política e à Análise de Políticas Públicas

**FLP 406 (graduação) · FLS 5028 (pós-graduação)** — Universidade de São Paulo,
Faculdade de Filosofia, Letras e Ciências Humanas (FFLCH), Departamento de Ciência Política (DCP).

Docente: Profa. Dra. Lorena G. Barberia · 1º semestre de 2027

**Site da disciplina:** https://lorena-barberia.github.io/Quant_Methods_PoliSci_Public_Policy/

## Sobre

Este repositório contém o site da disciplina, feito com [Quarto](https://quarto.org) e publicado pelo GitHub Pages. O site tem duas abas:

- **Programa** — informações gerais, objetivos, avaliação, calendário e bibliografia.
- **Aulas e Labs** — os 14 tópicos do curso, organizados em quatro partes, com conteúdo, laboratório e leituras de cada semana.

## Estrutura do repositório

| Arquivo / pasta | Para que serve |
|---|---|
| `_quarto.yml` | Configuração do site: abas, sumário, rodapé e tema |
| `index.qmd` | Aba **Programa** (página inicial) |
| `aulas.qmd` | Aba **Aulas e Labs** |
| `_faixa.qmd` | Faixa institucional (USP · FFLCH · DCP) incluída no Programa |
| `styles.scss` | Aparência: cores, fontes, estilo da faixa |
| `arquivos/` | Programa em PDF, fonte em LaTeX e materiais das aulas e labs |
| `imagens_logo/` | Logos institucionais|
| `docs/` | Site gerado pelo Quarto — **não editar à mão** |

## Como atualizar o site

Requisitos: [Quarto](https://quarto.org/docs/get-started/) e Git.

1. Edite os arquivos `.qmd` (o texto) ou o `_quarto.yml` (a estrutura).
2. Veja o resultado localmente: `quarto preview`
3. Gere o site completo: `quarto render` (atualiza a pasta `docs/`)
4. Salve e envie: `git add -A`, `git commit -m "descrição"`, `git push`

## Como publicar materiais de uma semana

1. Coloque o arquivo (slides em PDF, do-file, dados) na pasta `arquivos/`.
2. Em `aulas.qmd`, no tópico da semana, crie o botão (há um modelo comentado no Tópico 1).
3. Rode `quarto render` e faça o commit e o push.

## Contato

Dúvidas sobre a disciplina: lorenabarberia@usp.br
Dúvidas sobre o site: felipejmgarcia@usp.br.
## 