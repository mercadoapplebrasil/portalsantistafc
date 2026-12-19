# portalsantistafc.com.br (beta)

Blog com um post por dia, escrito por IA a partir de notícias já conferidas. Site estático no GitHub Pages (branch main, raiz).

- `index.html`: a página. O robô só troca o que fica entre os marcadores DATA, POST, AGENDA e ARQUIVO.
- `posts.json`: todos os posts, do mais novo para o mais antigo.
- `tools/post.py` e `tools/config.json`: o robô do post do dia e as instruções de escrita.
- `.github/workflows/post.yml`: roda o robô todo dia. Precisa do segredo `ANTHROPIC_API_KEY` do repositório.

Enquanto for beta, fica fora do Google (robots.txt e meta noindex).
