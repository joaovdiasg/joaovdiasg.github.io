# Manutenção

## Prévia e produção

Execute `quarto preview` na raiz para editar e visualizar inclusive rascunhos. Ao terminar, encerre a prévia e execute `quarto render`. A saída `_site/` é a versão de produção. Para testar busca e caminhos, sirva somente esta pasta via HTTP local. Nunca edite o HTML gerado à mão.

## Publicar um texto

1. Copie `_templates/post/` para `blog/posts/<slug>/`.
2. Preencha título, descrição, categorias e conteúdo; coloque figuras na pasta do texto e dê a cada uma texto alternativo e legenda.
3. Revise com `quarto preview`.
4. Adicione `date: AAAA-MM-DD` e remova `draft: true` quando o texto estiver pronto. Use `date-modified` para revisões substantivas, se necessário.
5. Faça `quarto render` e confira o índice do Blog, a página do texto, a busca e o RSS (`blog/index.xml`, quando houver conteúdo publicado).
6. A home e o Blog se atualizam automaticamente; a home exibe até três textos recentes.
7. Envie as fontes à branch principal.

## Pesquisa

Copie `_templates/projeto/` para `pesquisa/projetos/<slug>/`. Atualize título, resumo, categorias, situação e materiais no arquivo do projeto. Ao retirar `draft: true`, a listagem de trabalhos passa a incluí-lo automaticamente. As linhas da agenda na home e em Pesquisa são resumos gerais e não a lista de trabalhos.

## Currículo e foto

Atualize `cv.qmd` com informações verificadas. Quando houver um PDF destinado à divulgação, salve como `files/CV_Joao_Vitor_Goncalves.pdf` e inclua um link para ele no topo da página. Caso seja fornecido um retrato, adicione-o em `assets/images/retrato.jpg` com texto alternativo e limite a largura a cerca de 220 px no desktop. Não use a cópia original em Word nem contatos pessoais automaticamente.

## GitHub Pages

Confira **Settings → Pages → Source: GitHub Actions** uma vez. Na aba Actions, acompanhe `Publicar site Quarto`. Se houver falha, abra os logs do job que falhou, corrija as fontes e faça um novo commit. O workflow usa Quarto 1.10.18, `checkout@v6`, `setup@v2`, `upload-pages-artifact@v4` e `deploy-pages@v4`.

## Exemplo técnico local

`_docs/qa/` é um pequeno projeto independente (não renderizado pelo site). Rode `quarto render _docs/qa` para revisar equações, citação, tabela, figura e código. O resultado fica em `_docs/qa/_preview/`, fora do deploy. Não há dados de pesquisa nele.
