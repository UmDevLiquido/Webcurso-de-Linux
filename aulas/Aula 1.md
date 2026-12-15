---
theme: pink
author: BakaGuri/UmDevLíquido
date: DD/MM/YYYY
paging: Slide %d / %d
---

# Começando com o universo Linux

Olá, pequeno gafanhoto. 

Eu, BakaGuri/UmDevLíquido, criei esse pequeno minicurso para ajudar você na sua experiência com o Linux. Nessa primeira aula de introdução, será abordado os seguintes tópicos:

- O que é o Linux
- A história do Linux
- O que é Open Source
- Conceitos básicos do Linux

---

# O que é o Linux

O Linux é um Kernel, ou seja, o núcleo de um sistema operacional, onde pessoas personalizam ele com seus programas, desktops, seus próprios drivers e etc. Resumindo, é como se ele fosse um motor de um carro, onde você pode juntar ele com suas próprias peças e fazer o seu próprio carro, e esses carros são as Distribuições.

As distribuições, também chamadas de Distros, são o Linux "montado" com os softwares, drivers, desktop e etc. personalizados para você baixar e não ter dor de cabeça compilando o seu kernel, com cada uma tendo sua personalidade. Alguns exemplos de Distros são:
- Ubuntu
- Arch Linux
- Debian

---

# A história do Linux

O Linux começou em 1991, quando o estudante finlandês Linus Torvalds iniciou o desenvolvimento de um kernel inspirado no Unix e no Minix. Com a contribuição de desenvolvedores do mundo inteiro e a união com as ferramentas do projeto GNU, o Linux cresceu e se tornou a base de inúmeras distribuições. Hoje, está presente em servidores, smartphones Android, supercomputadores, dispositivos embarcados e computadores pessoais, continuando em constante desenvolvimento.

Linha do Tempo:

- 1969 ── Criação do Unix
  │
- 1983 ── Início do projeto GNU
  │
- 1991 ── Linus Torvalds inicia o Linux
  │
- 1992 ── Linux adota a licença GPL
  │
- 1993 ── Surgem Debian e Slackware
  │
- 1994 ── Linux 1.0 é lançado
  │
- 2004 ── Lançamento do Ubuntu, popularizando o Linux como desktop
  |
- 2013 ── Primeira versão do SteamOS
  |
- 2022 ── Steam Deck chega ao mercado com SteamOS 3 baseado em Arch Linux, apresentando assim o Linux ao mercado de games, junto com o Proton, desenvolvido pela Valve.

---

# O que é Open Source

Um dos triunfos do Linux sobre os demais sistemas operacionais é a sua filosofia de código aberto, assim qualquer um pode personalizar o Linux da maneira que quiser, então o Linus Torvalds liberou o seu código fonte, disponível pelo site kernel.org ou pelo GitHub. 

Hoje em dia, o Linux usa a licença GNU GPL versão 2, o GPLv2, que dá a liberdade para modificar, estudar e distribuir o seu código, inclusive permitindo você deixar o seu Linux pago, porém você não pode impedir alguém redistribuir o seu Kernel e outros componentes sob a licença GPL. Resumindo, você pode fazer o seu carro e cobrar pela sua venda, porém ainda o motor personalizado e algumas peças que você pegou vai ter o seu projeto técnico disponível para todos verem, menos a carroceria personalizada.

---

# Conceitos Básicos do Linux

Nesse tópico, abordaremos sobre alguns conceitos técnicos do Linux e de Sistemas Operacionais, entre eles:

1. Sistemas de Arquivos e o diretório Root
2. Usuários e Grupos
3. Super User e Permissões
4. Shell e terminal
5. Gerenciadores de pacotes
6. Ambientes Desktop

---

## Sistema de Arquivos e o diretório Root

Os sistemas de arquivos são a forma que o seu sistema consegue armazenar e organizar os arquivos, por exemplo o FAT que usa tabelas e o Ext que usa B-Trees. Entre alguns sistemas de arquivos temos:

- **Ext4**: 
> O sistema de arquivos mais usado no Linux, criado em 2006, mas só foi ter uma versão estável em 2008 com o Linux 2.6. Ele é usado hoje em dia pela sua estabilidade, desempenho e facilidade de recuperação. Suas principais desvantagens são a falta de recursos modernos e limite de inodes, ou seja, arquivos. Número máximo de arquivos for atingido, é necessário reformatar o disco, mesmo havendo espaço livre.

- **Btrfs**: 
> Sistema de arquivos moderno usado como padrão no Fedora, openSUSE, CachyOS e BigLinux. Destaca-se pelos snapshots (pontos de restauração do sistema), compressão nativa e proteção contra corrupção de dados. Como desvantagens, pode apresentar lentidão, fragmentação devido ao modelo Copy-on-Write e exigir manutenção periódica.

O diretório Root é a raiz da hirearquia de diretórios do Linux, não se limitando apenas ao Linux. Porém, cada sistema tem a sua arquitetura no diretório root, e no linux não é diferente. Aqui abaixo estão os diretórios principais do Linux. Mas calma! Apenas 7 desses vão cair na prova, marcados como importantes, então não se apavore tentando decorar todos ᗜˬᗜ

| Diretório | Finalidade |
|---|---|
| `/bin` | Comandos essenciais |
| `/boot` | Arquivos de inicialização |
| `/dev` | Arquivos de dispositivos (Importante) |
| `/etc` | Configurações do sistema (Importante) |
| `/home` | Diretórios pessoais (Importante) |
| `/lib` | Bibliotecas essenciais |
| `/media` | Montagem de mídias removíveis |
| `/mnt` | Montagem temporária |
| `/opt` | Programas adicionais |
| `/proc` | Informações de processos e kernel |
| `/root` | Diretório pessoal do superusuário (Importante) |
| `/run` | Dados temporários de execução |
| `/sbin` | Utilitários administrativos |
| `/tmp` | Arquivos temporários (Importante) |
| `/usr` | Programas e bibliotecas (Importante) |
| `/var` | Dados variáveis, como logs e caches (Importante) |

---

## Usuários e Grupos

O Linux é um sistema multiusuário, ou seja, permite que várias pessoas utilizem o mesmo sistema, cada uma com sua própria conta, permissões e arquivos.

- **Usuários**: representam as contas que podem acessar o sistema. Cada usuário possui um identificador único chamado UID (User ID), além de configurações e permissões próprias.

- **Grupos**: permitem reunir vários usuários para compartilhar permissões de acesso a arquivos, diretórios e recursos do sistema. Cada grupo possui um identificador chamado GID (Group ID).

Um exemplo é um computador sendo usado por professores, Guilherme e Lucas, e alunos, Miguel e Ana Clara. Os grupos são o "professores", com "Guilherme" e "Lucas" como usuários do grupo, e o grupo "Alunos", com os usuários "Miguel" e "Ana Clara".

Aqui temos alguns comandos que podem ser usados para manipular grupos e usuários:

| Comando | Função |
|---|---|
| whoami | Mostra o usuário atual |
| id | Mostra UID e GID |
| groups | Lista os grupos |
| useradd | Cria um usuário |
| groupadd | Cria um grupo |
| usermod  | Modifica um usuário |
| groupmod | Modifica um grupo existente |
| userdel | Remove um usuário |
| groupdel | Remove um grupo |

---

## Permissões

Cada arquivo e diretório possui permissões que determinam quem pode acessar e o que fazer com eles, existindo 3 tipos principais: 

| Permissão | Significado |
| --- | --- |
| r | Read (Leitura) |
| w | Write (Escrita) |
| x | Execute (Execução) |

Existem também níveis de acesso, que são conjuntos de permissões ditas para cada um, entre eles temos:

- User (u): Proprietário do arquivo
- Group (g): Usuários pertencentes ao grupo do arquivo
- Others (o): Os outros usuários

Para interpretar permissões, o formato sempre será esse: drwxrwxrwx, tendo cada parte o significado abaixo:

| Tópico | Bit 0 | Bit 1-3 | Bit 4-6 | Bit 7-9 |
| --- | --- | --- | --- | --- |
| Pedaço | d | rwx | rwx | rwx |
| Significado | Bit de diretório, se tiver setado, é **diretório**, se não, é **arquivo** | Permissões do usuário que criou | Permissão pro grupo que criou | Permissão para outros usuários | 

---

## Shell e Terminal

Dois conceitos importantes para quem usa o Linux, principalmente quando usamos o Termux no Android.

- **Shell** é um programa que interpreta comandos digitados pelo usuário e os executa, interagindo com o sistema operacional. Alguns exemplos são o bash, zsh, fish e o dash, porém nesse curso utilizaremos o bash pela sua compatibilidade.

- **Terminal** é a interface pela qual o usuário interage com o Shell, permitindo não só inserir comandos, mas disponibilizar outros recursos como IA, abrir múltiplos shells, guardar senhas e etc. Alguns exemplos são o GNOME Terminal, Konsole, Ghostty e até mesmo o Termux no Android.

Por isso, shell e terminal **NÃO** são a mesma coisa, um interage diretamente com o sistema operacional e não precisa de uma interface, podendo ser rodado pelo SSH, consoles virtuais e scripts, enquanto outro serve como uma interface.

---

## Gerenciadores de pacotes

Agora chegamos num ponto primordial do Linux, que são os gerenciadores de pacotes. Eles são os responsáveis por instalar, atualizar, configurar e remover programas no Linux, gerenciando dependências e até meta-pacotes com vários programas. 

Alguns exemplos deles são o:
    - APT, usado pelo Debian e seus derivados, como o Ubuntu
    - Pacman, usado pelo Arch Linux e seus derivados
    - Dnf, usado pelo Fedora e derivados
    - Zypper, usado pelo openSUSE
    - APK, usado pelo Alpine Linux
    - Emerge, usado pelo Gentoo
    - PKG, usado pelo FreeBSD e pelo Termux (não são o mesmo programa)

Quando você instala um programa, muitas vezes ele exige **dependências**, que são bibliotecas, programas ou outros componentes que o programa necessita para funcionar. Por exemplo, o Firefox necessita de uma biblioteca gráfica, toolkit gráfico, biblioteca de fontes e etc, que são suas **dependências**.

E como um apêndice, que não será cobrado na prova, temos os repositórios, que são servidores ou fontes que armazenam os pacotes com os programas, onde o gerenciador baixa e instala o programa no computador do usuário.

---

## Ambientes Desktop

Um **Desktop Environment (DE)** é um conjunto de componentes gráficos que fornece uma interface visual para interagir com o sistema operacional, incluindo janelas, painéis, menus, configurações e aplicativos. São eles quem deixam o Linux mais amigável e bonito para você usar, e não precisar de uma tela preta com texto branco o tempo todo.

Alguns exemplos de DEs são:
    - KDE Plasma: Altamente personalizável
    - GNOME: Interface moderna, minimalista e foca em simplicidade.
    - XFCE: Leve, tradicional e simples de usar
    - Cinnamon: Interface tradicional, familiar para usuários de Windows

Aviso: **NÃO confunda DEs, como o GNOME, com WMs como o i3, são coisas diferentes.**

---

# Valeu demais por assistir ᗜˬᗜ

Obrigado demais por ver a aula pessoal, espero que tenham entendido tudo. Caso fiquem com dúvidas, podem me perguntar pela DM. E os primeiros exercícios já estão no Discord. É isso, e tchau!