# Curso de Linux

Curso de Linux apresentado como uma coleção de aulas em slides para navegador.

## Estrutura do projeto

```text
aulas/
├── assets/
│   ├── img/
│   └── markdown/
│       ├── Aula 1.md
│       └── Aula 2.md
└── html/
    ├── index.html
    ├── aula1/
    │   └── index.html
    └── aula2/
        └── index.html
```

- [`aulas/html/index.html`](./aulas/html/index.html) é o menu das aulas.
- [`aulas/html/aula1/index.html`](./aulas/html/aula1/index.html) apresenta a Aula 1.
- [`aulas/html/aula2/index.html`](./aulas/html/aula2/index.html) apresenta a Aula 2, com instalação do Ubuntu e uma alternativa usando Debian com XFCE.
- [`aulas/assets/markdown`](./aulas/assets/markdown) contém o conteúdo das aulas em Markdown.
- [`aulas/assets/img`](./aulas/assets/img) contém as imagens usadas pelos slides.

## Tecnologias

- [Reveal.js](https://revealjs.com/) para apresentação, navegação e progresso dos slides.
- Markdown para separar o conteúdo dos HTMLs das aulas.
- Web Audio API para efeitos sonoros sem arquivos de áudio adicionais.
- jsDelivr para carregar o Reveal.js, os Markdown e as imagens.
- GitHub Pages para publicar a versão HTML.

## Comportamento das aulas

As duas aulas incluem:

- Navegação pelos controles do Reveal.js ou pelas setas do teclado.
- Som ao clicar em botões.
- Som ao avançar ou voltar slides pelas setas do teclado.
- Som especial ao chegar ao último slide.
- Botão para entrar ou sair da tela cheia.
- Bloqueio da orientação paisagem quando suportado pelo navegador.

## Arquitetura de publicação

O workflow [`deploy-html.yml`](./.github/workflows/deploy-html.yml) publica somente o diretório [`aulas/html`](./aulas/html) no GitHub Pages.

Os HTMLs das aulas carregam os arquivos Markdown e as imagens diretamente do repositório pelo jsDelivr:

```text
https://cdn.jsdelivr.net/gh/UmDevLiquido/Webcurso-de-Linux@main/aulas/assets/
```

Essa separação mantém o artefato do GitHub Pages pequeno: o Pages serve os HTMLs, enquanto o CDN entrega o conteúdo e os recursos estáticos.

## Teste local

Na raiz do projeto, execute:

```bash
python3 -m http.server 8000
```

Depois, acesse:

```text
http://localhost:8000/aulas/html/
```

## Publicação no GitHub Pages

1. Abra **Settings > Pages** no repositório.
2. Em **Build and deployment**, selecione **GitHub Actions**.
3. Faça push na branch `main` ou execute manualmente o workflow **Publish HTML**.
4. Acesse:

```text
https://UmDevLiquido.github.io/Webcurso-de-Linux/
```

O workflow é acionado por pushes na branch `main` ou pela execução manual (`workflow_dispatch`). Ele usa `actions/upload-pages-artifact` para enviar `aulas/html` e `actions/deploy-pages` para publicar o artefato.
