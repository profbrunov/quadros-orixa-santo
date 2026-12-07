# Quadros de Correspondência Orixá–Santo

Site estático (HTML, CSS e JavaScript, sem build) com o levantamento bibliográfico e as tabelas de correspondência entre orixás, voduns, inquices, orichas e santos católicos. Pesquisa de Bruno R. Véras.

## Arquivos
- `index.html`: o site inteiro (páginas, estilos e scripts).
- `dados.json`: bibliografia, tabelas transcritas e registros da Consulta. O site carrega este arquivo ao abrir.
- `.nojekyll`: faz o GitHub Pages servir os arquivos como estão.

## Ver no computador
O navegador bloqueia a leitura do `dados.json` se você abrir o `index.html` com duplo clique. Rode um servidor local na pasta:

    python3 -m http.server 8000

e abra http://localhost:8000.

## Publicar no GitHub Pages
1. Suba `index.html`, `dados.json` e `.nojekyll` na raiz de um repositório.
2. Em Settings → Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`.
3. O site fica em `https://<usuario>.github.io/<repositorio>/`.

## Atualizar os dados
Edite `dados.json` e faça commit; o site lê o arquivo a cada visita.
