<div align="center">

# 🌿 Studio Ghibli — Landing Page

Página inicial inspirada no **Studio Ghibli**, com destaque para o filme **A Viagem de Chihiro** (Hayao Miyazaki).

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![SASS](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

![Prévia do projeto](/image/Studio.jpeg)

</div>

---

## 📖 Sobre o projeto

Este projeto é uma **landing page** estática que recria a seção principal (*hero*) de um catálogo de filmes do Studio Ghibli. A página apresenta o filme *A Viagem de Chihiro*, com:

- Papel de parede em tela cheia com a ilustração do trem;
- Logo do Studio Ghibli e ícones de redes sociais no menu superior;
- Título, diretor e sinopse do filme;
- Botões de chamada para ação: **Assistir agora** e **Assista o trailer**;
- Layout **responsivo** para mobile, tablet e desktop.

## ✨ Funcionalidades

- 🎨 Identidade visual com paleta rosa (`#f1a5b1`) sobre fundo escuro;
- 📱 Design responsivo com *media queries* (mobile, tablet, desktop e ultrawide);
- 🖱️ Efeitos de *hover* nos botões e nos ícones de redes sociais;
- 🚫 Bloqueio de arrastar imagens (`dragstart`) via JavaScript;
- 🔤 Tipografia com Google Fonts (*Archivo* e *Andada Pro*).

## 🛠️ Tecnologias

| Tecnologia | Uso |
| --- | --- |
| **HTML5** | Estrutura semântica da página |
| **CSS3 / SCSS** | Estilização, variáveis CSS, Flexbox e responsividade |
| **JavaScript** | Comportamento do menu (impede o arrastar de imagens) |
| **Bootstrap 5.3.9** | Grid e utilitários (via CDN) |
| **Google Fonts** | Fontes *Archivo* e *Andada Pro* |

## 📂 Estrutura de pastas

```text
Studio-Ghibli/
├── css/
│   ├── global.scss      # Variáveis, reset e estilos globais
│   └── style.css        # Estilos da página e media queries
├── docs/
│   └── preview.png      # Imagem de prévia usada neste README
├── image/
│   ├── wallpaper.png    # Papel de parede
│   ├── image.svg        # Ilustração do Sem-Rosto (Kaonashi)
│   ├── logo.svg         # Logo do Studio Ghibli
│   ├── Play.svg         # Ícone do botão "Assistir agora"
│   └── logo-*.svg       # Ícones de redes sociais (Google, Facebook, Twitter, Instagram)
├── js/
│   └── menu.js          # Script do menu
├── public/
│   └── index.html       # Página principal
└── README.md
```

## 🚀 Como executar

> Os caminhos dos arquivos são **absolutos** (ex.: `/css/style.css`), então a **raiz do projeto** precisa ser servida por um servidor local. Abrir o `index.html` direto no navegador (`file://`) não carrega os estilos e imagens.

1. **Clone o repositório**

   ```bash
   git clone https://github.com/claubercorrea/Studio-Ghibli.git
   cd Studio-Ghibli
   ```

2. **Inicie um servidor local** (escolha uma opção):

   ```bash
   # Python
   python -m http.server 8000

   # ou Node.js
   npx serve .
   ```

   Ou use a extensão **Live Server** do VS Code com a raiz do projeto como diretório.

3. **Acesse no navegador**

   ```text
   http://localhost:8000/public/index.html
   ```

## 🎨 Paleta de cores

| Cor | Hex | Uso |
| --- | --- | --- |
| 🌸 Rosa (brand) | `#f1a5b1` | Botões e destaques |
| ⚫ Escuro | `#0b0a0a` | Texto sobre o botão principal |
| ⚪ Branco | `#ffffff` | Textos e ícones |

## 🔭 Melhorias futuras

- [ ] Preencher o `<title>` da página e adicionar *meta description*;
- [ ] Adicionar links reais nos botões e nas redes sociais;
- [ ] Incluir `alt` descritivo em todas as imagens (acessibilidade);
- [ ] Criar um carrossel com outros filmes do estúdio;
- [ ] Ajustar caminhos para relativos, permitindo abrir sem servidor.

## 👨‍💻 Autor

Feito por **Clauber Correa**.

[![GitHub](https://img.shields.io/badge/GitHub-claubercorrea-181717?style=flat&logo=github)](https://github.com/claubercorrea)

## ⚖️ Aviso

Este é um projeto **educacional**, sem fins comerciais. Studio Ghibli, *A Viagem de Chihiro* e todas as imagens e marcas relacionadas pertencem aos seus respectivos detentores de direitos.
