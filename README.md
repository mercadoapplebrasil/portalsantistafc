# portalsantistafc.com.br (beta)

Blog com posts diários, sem limite por dia, escrito por IA a partir de notícias já conferidas. Site estático no GitHub Pages (branch main, raiz).

- `index.html`: a página. O robô só troca o que fica entre os marcadores DATA, POST, AGENDA e ARQUIVO.
- `posts.json`: todos os posts, do mais novo para o mais antigo.
- `tools/post.py` e `tools/config.json`: o robô do post do dia e as instruções de escrita.
- `.github/workflows/post.yml`: roda o robô todo dia. Precisa do segredo `ANTHROPIC_API_KEY` do repositório.

Enquanto for beta, fica fora do Google (robots.txt e meta noindex).

## Post extra (22/12/2026, pedido do Lucas)
- Quando o Gol do Peixe registra uma contratação ou renovação OFICIAL (lista "Renovações e reforços", bloco AUTO:GESTAO de lá), o robô escreve um post extra só sobre o anúncio, além do post do dia. Um post por anúncio.
- O robô tenta três vezes por hora, das 9h às 23h de Brasília, porque o GitHub pula horários. Desde 01/01/2027 a tarefa diária "Gol do Peixe: atualizar site" (8h07) também o aciona quando termina (`.github/workflows/post.yml`). Sem novidade, não chama a API nem publica.
- Posts do dia sem limite (pedido do Lucas, 31/12/2026), das 8h em diante (Brasília): havendo notícia ainda não avaliada, o modelo decide quantos saem. O primeiro do dia é obrigatório; depois, só com fato novo. `tools/avaliadas.json` guarda o que ele já avaliou.
- `tools/config.json` › `extras_desde`: anúncios anteriores a essa data não ganham post extra.
- No `posts.json`, o post extra leva `"extra": true` e `"oficial": "<nome>|<tipo>|<data>"`. Apagar essa linha faz o robô escrever de novo.
