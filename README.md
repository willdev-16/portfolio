# Portfólio — Wilson Victor Paraíso Ferreira

Site pessoal de portfólio, feito com HTML, CSS e JavaScript puro (sem frameworks).

## Estrutura

```
portfolio-wilson/
├── index.html      → estrutura e conteúdo da página
├── css/
│   └── style.css   → todo o visual: cores, layout, responsividade, animações
└── js/
    └── script.js   → menu mobile e animação de entrada dos elementos ao rolar
```

## O que estudar em cada parte

**index.html**
- Como as seções são organizadas (`<header>`, `<section>`, `<footer>`)
- Uso de classes reutilizáveis (ex: `.btn`, `.tag`, `.card`) — a mesma classe é
  usada em vários lugares para manter o visual consistente sem repetir CSS
- Ícones via `devicon` (biblioteca externa de ícones de tecnologias) e SVG inline
  (o ícone de SQL, WhatsApp, GitHub e LinkedIn são desenhados direto no HTML)

**css/style.css**
- `:root { --variavel: valor; }` no topo — variáveis CSS (cores, espaçamentos,
  fontes) usadas no arquivo inteiro. Mudar uma variável muda o site todo.
- `@media (max-width: ...)` — regras que só valem em telas pequenas
  (é assim que o layout se adapta para celular)
- `display:grid` e `display:flex` — os dois sistemas de layout usados para
  organizar os cards e botões
- Animações com `@keyframes` e `transition`

**js/script.js**
- `document.getElementById` — pega elementos do HTML pra manipular
- `addEventListener('click', ...)` — abre/fecha o menu mobile
- `IntersectionObserver` — detecta quando um elemento entra na tela e adiciona
  uma classe pra ele aparecer com animação (é um recurso mais avançado, vale
  entender aos poucos)

## Como testar localmente
Basta abrir o `index.html` num navegador (Chrome, Firefox, etc). Como os
arquivos estão na mesma pasta com a mesma estrutura de sempre, tudo funciona
sem precisar de servidor.
