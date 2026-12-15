# CLAUDE.md

Portfólio pessoal de uma página do Jonathan Alves (desenvolvedor backend Java/Spring Boot), voltado a recrutadores da TOTVS.

## Leia antes de mudar algo

- [PRODUCT.md](PRODUCT.md): público, posicionamento, princípios e as provas disponíveis (imagens, links, contatos). É a fonte de verdade para o conteúdo.
- [DESIGN.md](DESIGN.md): tokens de cor, tipografia, espaçamento e componentes. Mudanças visuais seguem esse sistema.

## Estrutura

- `onePage.html`: a página inteira (HTML estático + um `<script>` inline no fim com a galeria do GoLog e os carrosséis de BI).
- `css/style.css`: todos os estilos, divididos por comentários de seção (`/* Apresentação */`, `/* Projetos */`, `/* BI */`...). Breakpoints em 900px e 680px no fim do arquivo.
- `assets/fonts/`: Geist auto-hospedada (woff2).
- `img/`: uma pasta por projeto (`golog/`, `gulositos/`, `ecodrive/`, `bi/`). Os arquivos numerados (`1_...`, `2_...`) seguem a ordem de apresentação escolhida pelo usuário; não renumere.

Não há build, dependências nem testes. Abra `onePage.html` direto no navegador.

## Convenções

- **Cache do CSS:** a página carrega `css/style.css?v=N`. Sempre que alterar o CSS, incremente `N` em `onePage.html`, senão o navegador mostra a versão antiga.
- **Idioma:** todo o texto da página é em português do Brasil, com acentuação correta. Mensagens de commit também em português (ex.: "Atualiza textos dos projetos").
- **Conteúdo real apenas:** não invente métricas, links de repositório/demo, níveis ou datas. Se faltar informação, pergunte.
- **Galeria do GoLog:** cada miniatura é um `<button>` com `data-src`, `data-w`, `data-h` e `data-caption`; ao adicionar imagem, preencha todos e mantenha o `aria-label` numerado.
- **Acessibilidade:** imagens com `alt` descritivo, ícones SVG com `aria-hidden="true"`, respeito a `prefers-reduced-motion`.
- **Edições com `sed`:** cuidado com valores repetidos no CSS (ex.: `object-position: 50% 70%` aparece em mais de um seletor). Prefira editar pela linha ou por um trecho único.

## Verificação visual

Depois de mudanças de layout, tire prints em desktop e celular com o Chrome headless e confira:

```bash
google-chrome --headless --disable-gpu --hide-scrollbars --window-size=1280,900 --screenshot=/caminho/desktop.png "file://$PWD/onePage.html"
google-chrome --headless --disable-gpu --hide-scrollbars --window-size=390,900 --screenshot=/caminho/mobile.png "file://$PWD/onePage.html"
```

Salve os prints fora do repositório (pasta temporária).

## Git

- Remoto: `origin` (GitHub). Trabalho em branches (ex.: `atualiza-portfolio`); `main` é a principal.
- `.impeccable/` (estado local do skill de design) não é versionado.
- Só faça commit ou push quando o usuário pedir.
