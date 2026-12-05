# Gamedev

## Avernus World Building

[Avernus World Building](avernus_world_building/) contém o material de mestre para construir Avernus no Foundry. O [índice de localizações](avernus_world_building/localizacoes.md) leva às fichas em Markdown. Mapas, terrenos e artes ficam em `assets/`. As notas próprias usadas como referência ficam em `referencias/`. O PNG original do mapa é versionado via Git LFS.

## Portfólio

O [site do portfólio](portfolio/site/) apresenta Avernus e Stormwreck. Os [documentos de trabalho](portfolio/docs/) e o [log do portfólio](portfolio/WORK_LOG.md) ficam fora da pasta publicada. O [documento de exploração de Stormwreck](portfolio/docs/stormwreck/exploration-system.md) é a fonte de trabalho para as regras de exploração.

O site estático usa `index.html`, `app.js` e `styles.css`. O JavaScript carrega os fragmentos de `pages/` pela navegação por hash. Para testar, sirva `portfolio/site/` por HTTP. Abrir o HTML por `file://` pode bloquear o carregamento dos fragmentos.

As páginas de mesa de Wildemount e seus arquivos vinculados ficam dentro do site para preservar os caminhos existentes em `/gamedev/tables/` e `/gamedev/docs/`.

## Arquivos locais

`reference-material/` é ignorada pelo Git. Nela ficam livros, PDFs de consulta, texto extraído, protótipos antigos e exportações locais. Como essa pasta fica no computador, mantenha uma cópia dos arquivos que você queira recuperar em outro dispositivo.

## GitHub Pages

O [workflow de publicação](.github/workflows/pages.yml) envia apenas `portfolio/site/` para o GitHub Pages e preserva o endereço do site. Para ativá-lo, selecione **GitHub Actions** em **Settings → Pages → Build and deployment → Source**. Depois, acompanhe a execução de **Deploy portfolio to GitHub Pages** em **Actions**.

A pasta publicada e a visibilidade do repositório são configurações diferentes. Num repositório público, os arquivos versionados ficam acessíveis pelo GitHub.
