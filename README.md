# Bella Beleza — Salão de Beleza

## Descrição do Projeto
O **Bella Beleza** é uma aplicação web desenvolvida para a disciplina de **Programação Web Front-End**. O projeto consiste no website de um salão de beleza, reunindo a apresentação dos serviços oferecidos, páginas de cadastro e login para agendamento, currículo da equipe e um painel administrativo funcional com armazenamento local no navegador (`localStorage`).

## Funcionalidades
- **Página Inicial (`index.html`):** Apresentação institucional do salão, catálogo de serviços (Cabelos, Unhas, Maquiagem e Estética), galeria de imagens, chamada para agendamento e rodapé com contatos e link para o currículo.
- **Cadastro e Login (`cadastro.html` e `login.html`):** Formulário de cadastro com validação de campos e redirecionamento para a tela de autenticação.
- **Painel Administrativo (`admin.html` + `script.js`):**
  - Cadastro de usuários (nome e e-mail) com registro automático de data e hora de envio.
  - Armazenamento persistente no navegador via **Web Storage (`localStorage`)** em uma chave única com objeto JSON.
  - Pesquisa dinâmica por nome ou e-mail.
  - Exclusão individual de itens, exclusão completa da lista e limpeza dos campos do formulário.
- **Currículo (`curriculo.html`):** Página com formação acadêmica, resumo profissional e competências técnicas.

## Tecnologias Utilizadas
- **HTML5** (Tags semânticas)
- **CSS3** (Layout responsivo com Flexbox, CSS Grid e variáveis CSS)
- **JavaScript** (Manipulação do DOM e API Web Storage / `localStorage`)
- **Google Fonts** (*Playfair Display*, *Inter*, *Merriweather* e *Roboto*)
- **Font Awesome** (Ícones)

## Estrutura do Projeto
```text
ProjetoWeb-1/
├── index.html          # Página principal do website
├── script.js           # Lógica JavaScript do painel administrativo (DOM e Local Storage)
├── foto.jpeg           # Foto de perfil utilizada no currículo
├── README.md           # Documentação do projeto
├── css/
│   ├── style.css       # Folha de estilos principal do site
│   └── curriculo.css   # Folha de estilos da página de currículo
└── html/
    ├── admin.html      # Painel administrativo de usuários
    ├── cadastro.html   # Página de cadastro
    ├── login.html      # Página de login
    └── curriculo.html  # Página de currículo dos integrantes
