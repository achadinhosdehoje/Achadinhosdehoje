# ⚡ Achadinhos de Hoje

Vitrine de ofertas selecionadas (tecnologia, áudio, celulares e acessórios) com links de afiliado.

## Como funciona

- `index.html` — a página do site (HTML, CSS e JavaScript em um arquivo só, sem dependências).
- `produtos.json` — a lista de ofertas exibidas. Para adicionar ou atualizar uma oferta, edite este arquivo.
- `imagens/` — fotos dos produtos, referenciadas pelo campo `img` de cada item.

Cada produto em `produtos.json` tem este formato:

```json
{
  "nome": "Fones Oppo Enco Buds3",
  "categoria": "Áudio",
  "preco": "R$ 269,10",
  "img": "imagens/oppo.jpg",
  "link": "https://meli.la/1xBxRtS"
}
```

A página tem busca, filtro por categoria, ordenação por preço e favoritos (salvos no navegador do visitante).

## Publicar

Ative o GitHub Pages em **Settings → Pages → Branch: `main` / (root)**. O site fica disponível em
`https://wilkersouza064-sys.github.io/Achadinhosdehoje/`.

> Alguns links são de afiliado. Preços e disponibilidade podem mudar na loja.
