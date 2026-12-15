# Curso de Linux

Curso de Linux com slides em dois formatos:

- **Versão HTML:** apresentação estática com Reveal.js, disponível no navegador;
- **Versão GoTTY:** ambiente interativo no terminal.

## Versão HTML

A versão pública fica em [`aulas/html`](./aulas/html):

```text
aulas/html/
├── index.html
└── aula1/
    └── index.html
```

O arquivo [`aulas/html/index.html`](./aulas/html/index.html) é o menu das aulas. A Aula 1 está em [`aulas/html/aula1/index.html`](./aulas/html/aula1/index.html).

Para testar localmente:

```bash
python3 -m http.server 8000
```

Acesse `http://localhost:8000/aulas/html/`.

### Publicação no GitHub Pages

1. Abra **Settings > Pages** no repositório.
2. Em **Build and deployment**, selecione **GitHub Actions**.
3. Faça push na branch `main` ou execute o workflow **Publish HTML** manualmente.
4. Acesse:

```text
https://SEU-USUARIO.github.io/curso-linux-gotty/
```

O workflow publica somente o conteúdo de [`aulas/html`](./aulas/html). Os demais arquivos do repositório não ficam disponíveis no site do GitHub Pages.

A versão HTML não precisa de servidor, banco de dados ou autenticação. O Reveal.js é carregado pelo CDN.

## Versão GoTTY

A versão interativa usa o GoTTY para apresentar os arquivos Markdown no terminal.

### Requisitos

- Linux
- [`fzf`](https://github.com/junegunn/fzf)
- O comando `slides` instalado
- [GoTTY](https://github.com/yudai/gotty)
- Arquivos Markdown (`.md`) do curso

### Configuração

Edite `/usr/local/bin/slides-shell` e defina `WORKSPACE` como o diretório onde estão os arquivos Markdown:

```bash
#!/bin/bash

WORKSPACE="/caminho/para/os/markdowns"
export WORKSPACE

while true; do
    clear

    FILE=$(find "$WORKSPACE" -type f -name '*.md' | fzf)

    if [ -z "$FILE" ]; then
        break
    fi

    slides "$FILE"
done
```
