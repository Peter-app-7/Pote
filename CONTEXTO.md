# Pote

App pessoal e lúdica para o iPhone (HTML, como o Organizador). Não é para vender nem para a família: é para mim.

- Endereço: https://peter-app-7.github.io/Pote/ (P maiúsculo)
- Repositório: github.com/Peter-app-7/Pote (público, GitHub Pages, ramo main)
- Uso: pelo ícone no ecrã principal do iPhone. O Safari tem dados à parte e serve só para testes.

## A ideia
- **Pote:** atiro papelinhos com coisas que me apetece fazer (livro, série, filme ou outra coisa). Carrego em Sortear e sai um. "Vou fazer" passa-o para Em curso; "Outro" sorteia de novo.
- **Já estou nisto:** botão na janela "Atirar um papel" que põe uma coisa diretamente em curso, sem sorteio (para o que já comecei). Se o papelinho já estava no pote, sai de lá.
- **Em curso:** no máximo dois livros e uma série ao mesmo tempo. Acabei (nota de 1 a 5, vai para a Estante), Desisti sem culpa, ou voltar ao pote. Enquanto o limite estiver cheio, o sorteio ignora esse tipo.
- **Videoclube:** catálogo curto, 5 filmes por semana, para descobrir coisas que não encontraria sozinho. Alugo um de cada vez. "Vi-o" leva-o para a Estante; "Já o tinha visto" tira-o da prateleira e não vai para a Estante.
- **Estante:** o mais recente avaliado em destaque e quatro prateleiras: livros por ler, livros lidos, séries vistas, filmes vistos.

## Regras decididas
- (13 dez 2026) Só sortear, sem escolher o tempo antes.
- (13 dez 2026) A Estante guarda o que faço com a app, mais duas exceções decididas depois:
  - prateleira **Livros por ler**: mostra os livros que estão no pote e os que estou a ler (contorno dourado);
  - **Livros lidos** começa com o meu histórico: 26 livros da estante de casa, sem nota.
- Limites em curso: 2 livros, 1 série. Não subir mais: a ideia é acabar, não acumular.
- Videoclube: nada de comédias (só ação com comédia), nada de terror; filmes pouco óbvios, bem avaliados no IMDb e no Rotten Tomatoes, de vários países. A lista não muda sozinha: há uma fila de semanas (`SEMANAS` no index.html) e troco com o botão "Semana N de 3 · trocar". Quando aparece "Última semana", peço mais 15 filmes ao Claude.
- Livros: primeiro os que tenho em casa por ler. O livro do mês do Lifeflow vai para uma lista de desejos e só entra no pote quando tiver menos de 3 por ler em casa.
- Pouca animação: o pote inclina e sai o papel; o livro sai da prateleira. Mais nada.
- Paleta escura e quente, títulos em Fraunces, papel escrito à mão em Caveat.
- Capas dos filmes: imagens originais geradas com o ambiente do filme, nunca os cartazes oficiais.

## Livros (13 dez 2026)
- Por ler (no pote): O Evangelho Segundo Jesus Cristo, Caim, Sapiens, A Promessa da Serpente, Mundos Paralelos, O Cérebro, O Homem que Não Conseguia Parar, Holocausto: Uma Nova História.
- A ler: Hábitos Atómicos, O Consolo da Filosofia.
- Série a ver: Nocturne.
- Lidos (histórico): O Sétimo Selo, A Mão do Diabo, A Chave de Salomão, A Fórmula de Deus, Nas Suas Palavras, A Cidade e as Serras, Obras Completas de Eça, A Morgadinha dos Canaviais, Uma Família Inglesa, O Código Da Vinci Descodificado, Corre, Michael, Corre!, Breve História de Quase Tudo, O Livro da Ciência, Alteração Primata, Viagem ao Poder da Mente, De Primatas a Astronautas, Como Tornar-se Doente Mental, As Origens de Tudo, A Evolução de Deus, A Desilusão de Deus, A Herança Perdida de Jesus, Quem foi/quem é Jesus Cristo?, Deus e o Sentido da Existência, A Minha Luta, As Grandes Profecias da História, A Nova Ordem Mundial.
- Fora: Como fazer tudo na Air Fryer.

## Dados
- Ficam no telemóvel (localStorage, chave `pote.v1`), separados entre a app do ecrã principal e o Safari. Antes de repor uma cópia, o estado anterior fica em `pote.v1.antes` (para desfazer).
- Cópia de segurança: Estante > Cópia > Guardar cópia > Guardar em Ficheiros > iCloud Drive/Pote. Aviso no Pote se passar uma semana sem cópia.
- Repor: Estante > Cópia > Repor de uma cópia (substitui tudo o que está na app).
- Nunca apagar o ícone do ecrã principal sem cópia: perdem-se os dados.

## Atualizações
- Desde a versão 2 (14 dez 2026) há um `sw.js` (service worker): a app vai buscar a versão nova sempre que há rede e funciona sem rede com a última que guardou. Já não é preciso esperar ~10 min: fechar a app e abrir de novo (às vezes duas vezes).
- A versão aparece no fundo de Estante > Cópia. Ao mudar a app, subir `VERSAO` no index.html e `CACHE` no sw.js.
- Se alguma vez teimar: abrir no Safari com `?v=N` no fim do endereço.

## Estado
- v1 feita a 13 dez 2026 (Pote, Videoclube, Estante, cópia). Cópia de segurança testada e a funcionar.
- No mesmo dia: prateleira "Livros por ler", lombadas reais recortadas das fotos (8 livros), histórico de 26 lidos, botão "Já estou nisto", limite de 2 livros.
- Terça (15 dez): fotos melhores da estante (de frente, luz uniforme, uma prateleira de cada vez, sem flash), mais Hábitos Atómicos e O Consolo da Filosofia. Com elas: refazer todas as lombadas com fotos reais e pôr a estante como fundo.
- Por fazer: trocar os filmes todas as semanas, lista de desejos, ligação ao Lifeflow, estrelas para os lidos do histórico (se quiser).
- 14 dez, versão 2 (revisão): layout flexível (nada cortado em iPhones pequenos nem com 3 coisas em curso); "Em curso" numa fila compacta sem "Ler/Ver" repetido; aviso de cópia que abre logo a cópia; aviso quando livros/séries estão fora do sorteio; "Desfazer" ao tirar papelinhos, desistir, acabar outras coisas ou tirar filmes; papelinhos repetidos bloqueados; reposição de cópia com confirmação e "Desfazer a última reposição"; videoclube guarda o filme escolhido pelo nome (trocar a lista já não baralha) e mostra há quantos dias está alugado; contadores nas prateleiras; coisas feitas do pote contadas na Estante; funciona sem rede.
- 14 dez, versão 3: fila de 15 filmes (3 semanas) com botão para trocar; 10 papelinhos "outro" novos no pote (entram uma só vez: café num sítio novo, receita nova, caminhada sem telemóvel, pôr do sol na praia, ligar a um amigo, museu/exposição no Porto, documentário curto, três coisas boas da semana, pequeno-almoço demorado, aprender uma coisa em 20 min); contador de sorteios aceites no fundo da Estante.
- 14 dez, versão 4: capas geradas para 8 dos 10 filmes novos (img/filme6–13). Faltam A Caça e Shoplifters (semana 3), ainda com capa provisória: a quota de imagens do Hugging Face acabou outra vez.
- Teste: até 3 jan 2027 (lembrete no iPhone, lista Tarefas). Fica se: pelo menos 1 coisa acabada e 3 sorteios aceites. Senão: simplificar ou deixar cair.

## Ficheiros
- `index.html` — a app inteira.
- `sw.js` — funciona sem rede e apanha atualizações logo.
- `img/` — pote, estante, 5 capas de filmes, ícone.
- `img/lombadas/` — 8 lombadas recortadas das fotos da estante.
- No Mac (quando houver): `~/Projetos/Pote`, com entrada em `~/Projetos/INDICE.md`.
