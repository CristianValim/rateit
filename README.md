# Rating às Cegas

Jogo de "blind ranking": 10 coisas aleatórias, notas de 1 a 10, cada nota só uma vez, sem mudar depois. No fim partilhas a folha e um link de desafio com as mesmas 10 coisas.

Site: https://cristianvalim.github.io/rateit/

- `PRODUCT.md` e `DESIGN.md`: produto e sistema de design (método impeccable, como no IntoIt).
- Os itens estão em `ITEMS` no `index.html`. O id de cada item é a sua posição na lista completa (trash → pessoas → comida → vida → kinks) e é usado nos links de desafio: **novos itens só no fim da lista `kinks`** (ou uma categoria nova no fim de `ORDER`), nunca reordenar nem apagar.
- A aba "Só adultos" (Kinks) fica fora do "Tudo" e pede confirmação de 18+.
- Modo escuro: segue o telemóvel, com botão no rodapé.
- Deploy automático no push para `main` (`.github/workflows/pages.yml`).
