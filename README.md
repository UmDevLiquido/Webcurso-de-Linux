# Curso de Linux

Slides e ambiente interativo para acompanhar o curso de Linux, servido pelo GoTTY.

## Requisitos

- Linux
- [`fzf`](https://github.com/junegunn/fzf)
- O comando `slides` instalado
- [GoTTY](https://github.com/yudai/gotty)
- Arquivos Markdown (`.md`) do curso

## Configuração

Edite `/usr/local/local/bin/slides-shell` e defina `WORKSPACE` como o diretório onde estão os arquivos Markdown:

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