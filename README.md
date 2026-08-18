# Lisieux Almofadas — Linktree

Página estilo Linktree desenvolvida para a **Lisieux Almofadas**, cliente Magazord, reunindo em um único link o acesso à loja, aos destaques de produtos e aos canais de atendimento da marca.

🔗 **Demo:** [lisieuxalmofadas.com.br/link-tree](https://www.lisieuxalmofadas.com.br/link-tree)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

## Sobre o projeto

O projeto reproduz o formato "link in bio" (bem popular no Instagram/TikTok) com a identidade visual da Lisieux, trazendo:

- Logo e assinatura da marca ("Para uma casa que acolhe.")
- Atalhos para a loja e para categorias em destaque (favoritos, almofadas & composições, mantas)
- Cartões de contato direto via WhatsApp com o time de atendimento
- Layout responsivo, com plano de fundo e proporções adaptadas para mobile e desktop

Este projeto foi feito para um cliente real e adaptado aqui para compor meu portfólio.

## Tecnologias utilizadas

- **HTML5** — estrutura semântica da página
- **CSS3** — estilização, com uso de nesting nativo (`&`) e media queries para responsividade

## Estrutura do projeto

```
Linktree-Lisieux/
├── assets/              # Ícones, logo e imagens de fundo (mobile/desktop)
├── css/
│   └── styles.css       # Estilos da página
├── index.html           # Estrutura principal do Linktree
└── README.md
```

## Funcionalidades

- ✅ Layout mobile-first, com breakpoint em `720px` para versão desktop
- ✅ Efeito de hover nos cartões de link (destaque, sombra e borda)
- ✅ Imagens de fundo distintas para mobile e desktop
- ✅ Cartões de contato dedicados por atendente, com ícone do WhatsApp

## Como visualizar localmente

Por ser um projeto estático (HTML + CSS puro), basta:

1. Clonar ou baixar o repositório
2. Abrir o arquivo `index.html` diretamente no navegador

Não há dependências ou processo de build.