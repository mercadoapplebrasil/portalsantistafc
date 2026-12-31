# Portal Santista (portalsantistafc.com.br)

Blog do Santos com posts diários, sem limite por dia, escrito por IA. BETA. Site estático no GitHub Pages, branch `main`, pasta raiz. Detalhes: `README.md`.

## Aqui
- Beta: fora do Google (`robots.txt` e `noindex`). Não tirar as travas nem apontar outro site para cá sem ordem do Vila.
- `posts.json` é do robô `post.yml` (`tools/post.py`). No `index.html`, não mexer entre os marcadores DATA, POST, AGENDA e ARQUIVO.
- Post extra só para contratação ou renovação oficial (regra no `README.md`).
- O `tools/post.py` daqui é diferente do da Agenda do Governo: não copiar um por cima do outro.

## Regras de todos os sites
- Textos em português do Brasil. Na tela, escreva "notificação", nunca "aviso".
- `git pull --rebase` antes de editar e antes do push: há robôs e tarefas publicando nos repositórios. Nada de comando destrutivo no git.
- Só entra informação com fonte. Nada de segredo, senha ou dado de cliente aqui: o repositório é público.
- Mudou visual ou código: abrir em 375 e 414 px, no claro e no escuro, sem rolagem lateral, sem erro de JavaScript e sem imagem quebrada. Depois do push, conferir se o GitHub Pages publicou.
- Não apagar `CNAME` nem os ícones da raiz.
- Padrão completo: `.github/PADRAO-SITES.md` no repositório lotoavenida e `PADRAO.md` no Bolaoloteca.
