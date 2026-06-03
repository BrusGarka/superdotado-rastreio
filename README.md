# superdotado-rastreio

Autoavaliação com a **Escala de Avaliação de Superdotação em Adultos** (Linda Silverman, tradução Michele Cousseau, 2023).

## Conteúdo

| Arquivo | Descrição |
|---------|-----------|
| [`index.html`](index.html) | Questionário interativo (38 itens, escala 1–5) |
| [`docs/escala-cousseau.pdf`](docs/escala-cousseau.pdf) | Material de referência (Cousseau) |
| [`sessions/brusgarka.json`](sessions/brusgarka.json) | Sessão gravada com respostas e relatório |

## Uso local

Abra `index.html` no navegador ou sirva a pasta:

```bash
cd superdotado-rastreio
python3 -m http.server 8765
# http://localhost:8765/?sessao=brusgarka
```

## Sessão gravada (BrusGarka)

URL com respostas e resultado já calculados:

```
index.html?sessao=brusgarka
```

**Resumo (03/06/2026):**

- Pontuação total: **158** / 190  
- Questões com nota 4 ou 5: **28** / 38 (**74%**)  
- Média: **4,16**  
- Veredito: **Alta probabilidade de superdotação** (≥ 25 itens em 4–5, critério Silverman)

## GitHub Pages (opcional)

Em **Settings → Pages**, source **Deploy from branch** → `main` → `/ (root)`.

Depois: `https://brusgarka.github.io/superdotado-rastreio/?sessao=brusgarka`

## Referência

Instrumento de identificação para adultos (GDC, 2005/2011). Cousseau (2023): confiabilidade e validade preditiva em estudos de 2007 e 2016.
