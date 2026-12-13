# Pote

App pessoal e lúdica para o iPhone (HTML, como o Organizador). Não é para vender nem para a família: é para mim.

## A ideia
- **Pote:** atiro papelinhos com coisas que me apetece fazer (livro, série, filme ou outra coisa). Carrego em Sortear e sai um. "Vou fazer" passa-o para Em curso; "Outro" sorteia de novo.
- **Em curso:** no máximo um livro e uma série ao mesmo tempo. Acabei (dou nota de 1 a 5 e vai para a Estante), Desisti sem culpa, ou voltar ao pote.
- **Videoclube:** catálogo curto, 5 filmes por semana, para descobrir coisas que não encontraria sozinho. Alugo um de cada vez. "Vi-o" leva-o para a Estante; "Já o tinha visto" tira-o da prateleira e não vai para a Estante.
- **Estante:** o mais recente em destaque e três prateleiras (livros lidos, séries vistas, filmes vistos).

## Regras decididas (13 dez 2026)
- Só sortear, sem escolher o tempo antes.
- A Estante só guarda o que faço com a app. Começa vazia.
- Videoclube: nada de comédias (só ação com comédia), nada de terror; filmes pouco óbvios, bem avaliados no IMDb e no Rotten Tomatoes, de vários países.
- Livros: primeiro os que tenho em casa por ler (a partir de fotos da estante). O livro do mês do Lifeflow vai para uma lista de desejos e só entra no pote quando tiver menos de 3 por ler em casa.
- Pouca animação: o pote inclina e sai o papel; o livro sai da prateleira. Mais nada.
- Paleta escura e quente, títulos em Fraunces, papel escrito à mão em Caveat.
- Capas dos filmes: imagens originais geradas com o ambiente do filme, nunca os cartazes oficiais.

## Dados
- Ficam no telemóvel (localStorage, chave `pote.v1`).
- Cópia de segurança: Estante > Cópia > Guardar cópia > Guardar em Ficheiros > iCloud Drive/Pote. Aviso no Pote se passar uma semana sem cópia.

## Estado
- v1 feita a 13 dez 2026 (Pote, Videoclube, Estante, cópia).
- Por fazer: foto da minha estante (fundo + lista de livros por ler), trocar os filmes todas as semanas, lista de desejos, ligação ao Lifeflow.
- Teste: 2 a 3 semanas para ver se a uso de facto.

## Ficheiros
- `index.html` — a app inteira.
- `img/` — pote, estante, 5 capas de filmes, ícone.
