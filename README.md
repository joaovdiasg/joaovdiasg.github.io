# Site acadêmico — João Vitor Dias Gonçalves

Site pessoal em português, feito com Quarto e destinado ao GitHub Pages. O endereço planejado é `https://joaovdiasg.github.io/`.

## Prévia e produção

Instale o [Quarto](https://quarto.org/docs/get-started/) na versão **1.10.18**, usada no desenvolvimento e fixada no workflow.

Na raiz deste projeto:

```bash
quarto --version
quarto preview
quarto render
```

`preview` é para revisão editorial, incluindo rascunhos. `render` gera a versão pública em `_site/` e oculta o conteúdo marcado como `draft: true`. Após renderizar, abra `_site/index.html`, ou sirva apenas `_site/` com um servidor HTTP local para testar busca e caminhos.

Não é necessário instalar R, Julia ou Python para construir o site.

## Editar

| Conteúdo | Arquivo |
| --- | --- |
| Apresentação e contato | `index.qmd` |
| Formação e experiência | `cv.qmd` |
| Agenda de pesquisa | `pesquisa/index.qmd` |
| Projetos detalhados | `pesquisa/projetos/<slug>/index.qmd` |
| Posts | `blog/posts/<slug>/index.qmd` |
| Visual | `assets/styles/theme.scss` |
| Menu e metadados | `_quarto.yml` |

Use os modelos em `_templates/` e consulte o [manual de manutenção](_docs/manutencao.md) e as [pendências editoriais](_docs/pendencias.md).

## Publicar pelo GitHub Pages

As fontes ficam na branch `main` de `joaovdiasg/joaovdiasg.github.io`. Em **Settings → Pages**, selecione **GitHub Actions** como fonte. O workflow `.github/workflows/publish.yml` instala o Quarto, renderiza, envia somente `_site/` e publica com `deploy-pages`.

Cada push em `main` dispara uma publicação; pull requests apenas renderizam. Também é possível executar manualmente pela aba Actions. Não versionar `_site/` nem usar `gh-pages`.

O rascunho é um estado editorial, não uma proteção de privacidade: o código-fonte de um repositório público pode ser lido. Não inclua material confidencial.
