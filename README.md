# Rating às Cegas

Jogo de "blind ranking": 10 coisas aleatórias, lugares de 1 (preferido) a 10, cada lugar só uma vez, sem mudar depois. No fim partilhas a folha e um link de desafio com as mesmas 10 coisas.

Site: https://cristianvalim.github.io/rateit/

- `PRODUCT.md` e `DESIGN.md`: produto e sistema de design (método impeccable, como no IntoIt).
- Os itens estão em `ITEMS` no `index.html`. O id de cada item é a sua posição na lista completa (trash → pessoas → comida → vida → kinks) e é usado nos links de desafio: **novos itens só no fim da lista `kinks`** (ou uma categoria nova no fim de `ORDER`), nunca reordenar nem apagar.
- Dois modos: normal (tudo misturado) e kink (só kinks, pede confirmação de 18+).
- 1 = preferido (no topo), 10 = o pior.
- Modo escuro: segue o telemóvel, com botão no rodapé.
- Idiomas: português do Brasil e inglês. Padrão = idioma do aparelho; botão no rodapé para trocar. Cada item é `[emoji, pt-BR, en]`; os textos da interface estão em `T`.
- Ecrã de jogo: layout B (cartão grande + teclado 2×5).
- Deploy automático no push para `main` (`.github/workflows/pages.yml`).
