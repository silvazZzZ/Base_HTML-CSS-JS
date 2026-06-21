## 📁 Estrutura de Pastas

Este projeto utiliza uma organização clara e escalável para landing pages e sites estáticos.

### Estrutura do Projeto

```bash
/
├── src/
│   ├── assets/
│   │   ├── css/
│   │   └── images/
│   │       ├── global/          # Imagens globais (logos, backgrounds, etc.)
│   │       ├── pages/           # Imagens específicas por página
│   │       └── svg/             # Ícones e vetores SVG
│   ├── pages/
│   │   ├── checkout/            # Página de Checkout
│   │   ├── index/               # Página Inicial (Home)
│   │   └── sobre/               # Página Sobre
│   └── scripts/                 # Arquivos JavaScript
│
├── .editorconfig               # Configuração do editorconfig
├── .gitignore                  # Arquivos que o git ignora
├── .prettierignore             # Arquivos que o Prettier ignora
├── prettier.config             # Configurações do Prettier
└── README.md
```
## Detalhamento das Pastas

  ```bash
  Pasta / Arquivo, Finalidade

src/ ---> Contém todo o código-fonte do projeto

src/assets/css/ ---> Arquivos de estilos CSS

src/assets/images/global/ ---> Imagens reutilizáveis em todo o site

src/assets/images/pages/ ---> Imagens específicas de cada página

src/assets/images/svg/ ---> Ícones em formato SVG

src/pages/index/ ---> Página inicial da landing page

src/pages/sobre/ ---> "Página ""Sobre nós"" ou institucional

src/pages/checkout/ --->Página de conversão / checkout

src/scripts/ ---> Scripts JavaScript do projeto

.editorconfig ---> Configurações padronizadas do editor

.prettierignore ---> Arquivos ignorados pelo Prettier

prettier.config ---> Configuração do Prettier
```
