# O Ambiente Perfeito para Linux

Fala aí, pequeno Pinguim

Pelo sucesso do curso e boa recepção dele, apresento a segunda aula do nosso curso de Linux.
Hoje iremos preparar o nosso ambiente Linux para aulas futuras. E a aula apresentará como setar o seu ambiente em:

- [Computador: Clássico](./#/1) para quem quer instalar o Linux no PC
<!-- Computador: WSL2 para quem quer continuar no Windows mas ter a experiência de usar o Linux -->
- Android: Termux para quem quer aprender Linux pelo celular e ter a experiência do Linux

Também, ao contrário da primeira aula, você precisará do seu computador em mãos.
Então estale os dedos e vamos começar a preparar o nosso computador.

![Angolano Hacker](https://cdn.jsdelivr.net/gh/UmDevLiquido/Webcurso-de-Linux@main/aulas/assets/img/hacker-angolano.jpg)

---

# Computador: Clássico

Se você quer trocar o seu PC para Linux permanentemente ou instalar o Linux num HD externo, usaremos esse método, que é o método clássico.
O método principal usa o Ubuntu, uma distro muito conhecida. Também deixamos uma sessão alternativa para quem quer instalar o Debian.

> ⚠️ E pelo **AMOR DO SANTO TUX**, cuidado para não formatar o seu Windows se você precisa dele

Alguns requisitos antes de começar:
- Pendrive de pelo menos 8GB
- HD Externo (se você não for usar mais Windows)
- Um Backup do seu Windows (proteção anti-erros humanos)
- Fé e calma, demora um pouco mesmo

Então bora começar a instalação.

---

## Primeiro Passo: Instalando as ferramentas

Para preparar a instalação, você terá que baixar a ISO de instalação do [Ubuntu](https://ubuntu.com/), disponível no site oficial. (Só clicar na palavra Ubuntu)

> Detalhe que vai demorar um pouco pra baixar, por ser 5 GBs, então talvez você vai ter que esperar 1 dia se tua internet for horrível.

Também vamos instalar o [Rufus](https://rufus.ie/pt_BR/), que é a ferramenta que vamos usar para formatar o nosso pendrive, que também dá pra baixar na página oficial. (Só clicar em Rufus)
Só não esqueça de instalar a versão certa, caso seu PC seja de 32 bits, instale a versão x86, e caso seu PC seja de 64 bits, instale a versão x64.
Pra verificar se o Windows é de 32/64 bits, só fazer Win + R, digitar "msinfo32" e de Enter. Depois procure por "Tipo de sistema" e lá vai aparecer.

> **Recomendação: Instale a versão Portable do Rufus, que não precisa de instalador, caso esteja usando a versão de 32 bits** 


---

## Segundo Passo: Formatando o Pendrive

Após você baixar a ISO e o Rufus, conecte o Pendrive no seu PC, então você vai abrir o Rufus.
O Rufus vai estar com uma tela parecida com a imagem abaixo
![Rufus](https://cdn.jsdelivr.net/gh/UmDevLiquido/Webcurso-de-Linux@main/aulas/assets/img/ubuntu_rufus.png)

E então, em Device, você vai selecionar o seu Pendrive que você vai formatar. Após isso, você vai escolher o seu sistema de partição:
- Se o seu PC for muito velho e de 32 bits, use o MBR.
- Porém se o seu for de 64 bits, use o GPT.

Daí você coloca uma Label pro nome que tu quer botar no seu pendrive e o sistema de arquivos FAT32.
Após isso tudo, pode clicar no botão "Começar" e depois "OK" e "modo ISO" para começar a formatação do Pendrive e, quando terminar, vamos pro próximo passo.

---

## Terceiro Passo: Entrando no instalador

Após a formatação do Pendrive, vamos ir no setup do seu PC, e você tem que setar para ele bootar o Pendrive. Para fazer isso, você vai ter que desligar o seu PC e religa-lo, apertando a tecla de seleção de dispositivo, que cada marca de placa-mãe tem a sua, porém as mais comuns são essas:
| Marca | Tecla |
| --- | ---|
| Acer | F12, Esc ou F9 |
| Asus | Esc em Desktop ou F9 em Notebooks |
| Compaq Presario | Esc ou F9 |
| Dell, eMachines e Toshiba | F12 |
| HP | F9 ou Esc -> F9 |
| Intel | F10 |
| Lenovo | F12 (às vezes F8 + F10 ou Fn + F11)
| NEC | F5 |
| Samsung | F10 ou F12 |
| Sony (VAIO) | F11 (VGN: Esc / F10) |

E então, você vai selecionar o seu Pendrive, e voilà, o instalador vai iniciar. E agora podemos ir pro próximo passo.

---

## Quarto Passo: Instalando o Linux

Esse passo é aonde muita pessoa erra.
Após ligar o Linux, vai aparecer uma tela de "Testar o Ubuntu" ou "Instalar o Ubuntu", caso esteja em inglês, só selecionar na barra lateral.
Nesse passo você vai instalar o Linux no seu HD ou SSD. E, como eu havia dito, **CUIDADO** no passo de selecionar o seu HD/SSD para não colocar o Linux no seu HD com o Windows, caso contrário você vai perder o Windows. 

E também nesse passo você seleciona o idioma, teclado, nome de usuário e etc. Após escolher, essas configurações, o seu pc vai demorar de alguns minutos até algumas horas, vai do PC de cada um. 

Enfim, após alguns minutos, o seu PC vai reiniciar, e caso pedir alguma configuração inicial, só preencher com as suas configurações.
Após isso, conectado a Internet, só abrir o terminal (Ctrl+Alt+T) e coloque:
```bash 
sudo apt update && sudo apt upgrade
```

Assim você vai atualizar seu Linux e os seus pacotes, além de instalar alguns pacotes extras que serão úteis.

---

## Quinto Passo: Instalando os Drivers e finalizando a Instalação

Para instalar os Drivers, o Ubuntu já possui uma ferramenta para isso chamada Softwares e Atualizações. Então para abrir é só:

1. Abrir o menu de aplicativos
2. Pesquise por "Softwares e Atualizações"
3. Entre na aba **Drivers adicionais**
4. Aguarde a detecção de drivers proprietários disponíveis
5. Se houver algum recomendado, selecione e aplique.

E voilà, temos o nosso Ubuntu instalado e você pode começar a explorá-lo e utilizar ele nas nossas aulas.
E após esse método, temos um mais fácil que não precisará de um pendrive para instalar, que é o próximo
E, caso você tenha instalado num HD secundário, para selecionar o HD é só selecionar pelo menu de boot, como foi feito no [Terceiro Passo](./#/4)

---

# Computador: Clássico — Alternativa: Debian com XFCE

Caso você tenha um computador mais fraco ou não goste do Ubuntu, você pode também instalar o Debian com o ambiente gráfico XFCE, uma combinação mais leve que o Ubuntu mas com quase a mesma facilidade.
Ela usa os mesmos requisitos e cuidados do método anterior: pendrive de pelo menos 8 GB, backup do Windows e atenção na hora de escolher o HD ou SSD.

> ⚠️ **Não siga os passos do Ubuntu e do Debian ao mesmo tempo.** Escolha uma das duas distros e siga apenas a sessão correspondente.

---

## Primeiro Passo: Baixando o Debian

Baixe a ISO do [Debian](https://www.debian.org/download), disponível no site oficial.
Para quem está começando, recomendamos a versão **stable** do Debian. Se quiser uma instalação menor e tiver Internet durante a instalação, escolha a ISO **netinst**.

Também será necessário o [Rufus](https://rufus.ie/pt_BR/), que já foi apresentado no método do Ubuntu.
Se você ainda não instalou o Rufus, siga as instruções do [Primeiro Passo do Ubuntu](./#/2).

---

## Segundo Passo: Criando o pendrive de instalação

Conecte o pendrive ao seu PC e abra o Rufus.
Selecione o pendrive em **Device**, escolha o esquema de partição correto:

- **MBR** para PCs muito antigos ou de 32 bits
- **GPT** para PCs atuais de 64 bits

Selecione a ISO do Debian e clique em **Começar**.
Caso o Rufus pergunte se quer usar o modo ISO ou DD, escolha **DD** para criar uma imagem do Debian mais compatível.
Confirme a formatação e aguarde até o processo terminar.

---

## Terceiro Passo: Iniciando o instalador do Debian

Desligue o PC, ligue-o novamente e aperte a tecla de seleção de dispositivo.
Selecione o pendrive do Debian e, no menu de boot, escolha **Graphical install** para usar o instalador com interface gráfica.

Se o seu PC tiver problemas com o modo gráfico, você pode escolher **Install** para usar o instalador em modo texto.

---

## Quarto Passo: Instalando o Debian

No instalador, escolha o idioma, o teclado e configure a rede.
Depois, defina o nome do computador, o usuário e as senhas solicitadas.

Na etapa de particionamento, selecione o HD ou SSD onde o Debian será instalado.
**Tenha muito cuidado para não escolher o disco que contém o Windows**, caso queira manter o Windows no computador.

Para uma instalação simples, use a opção **Guiado - usar o disco inteiro** e escolha o disco correto.
Ao chegar na seleção de softwares, desmarque o **GNOME** e marque o **Xfce**.
Mantenha selecionados os utilitários padrão e, caso o instalador mostre a opção **Debian desktop environment**, deixe-a marcada para instalar os componentes básicos do ambiente desktop.

Por fim, confirme a instalação do carregador de boot **GRUB** no disco principal.
Após a instalação terminar, retire o pendrive e reinicie o PC.

---

## Quinto Passo: Atualizando o Debian

Após entrar no Debian, abra o terminal e execute:

```bash
sudo apt update && sudo apt upgrade
```

Caso o comando `sudo` não esteja disponível, execute `su -`, digite a senha do root e use:

```bash
apt update && apt upgrade
```

Pronto! O Debian está instalado e atualizado.
Se o Wi-Fi, vídeo ou outro hardware não funcionar, procure o pacote de firmware correspondente ao seu equipamento antes de instalar drivers adicionais.

---

# Android: Termux

Caso você não tenha um PC, mas possui um celular com Android, você pode instalar o Termux, que é um Terminal que roda em cima do Linux.
E você só vai precisar de um celular com Android e Internet para instalar o Termux.
E a instalação vai precisar de só 4 passos. Então vamos instalar o Termux.

---

## Primeiro Passo: Instalar o APK do Termux e X11

O primeiro passo é baixar o APK do Termux e o aplicativo Termux:X11, ambos disponíveis em:

- [Termux (F-Droid)](https://f-droid.org/pt_BR/packages/com.termux/)
- [Termux:X11 (GitHub)](https://github.com/termux/termux-x11/releases)

Após baixar o APK do Termux, você vai até o gerenciador de arquivos do seu celular e seleciona onde salvou o APK. Depois, clique nele para iniciar a instalação.

Faça o mesmo procedimento com o APK do Termux:X11.

> ⚠️ **Aviso:** Recomendamos utilizar a versão do F-Droid para o Termux, pois ela oferece uma experiência estável e compatível com os pacotes disponíveis. Evite misturar instalações de diferentes fontes, pois isso pode causar conflitos de assinatura.

**Observação:** O Termux:X11 possui dois componentes: o aplicativo Android e o pacote complementar que será instalado posteriormente pelo próprio Termux.

---

## Segundo Passo: Atualizar e preparar o Termux

Após instalar o Termux, abra o aplicativo e execute os comandos abaixo, um por vez:

```bash
pkg update && pkg upgrade
termux-setup-storage

pkg install x11-repo
pkg install termux-x11-nightly pulseaudio dbus xfce4 xfce4-terminal
```

Esses comandos vão atualizar os pacotes do Termux, permitir o acesso aos arquivos do celular e instalar os componentes necessários para nosso ambiente gráfico.

Também instalaremos o XFCE4, um ambiente desktop leve e personalizável.

---

## Terceiro Passo: Configurar o ambiente gráfico

Agora que instalamos o Termux e os pacotes necessários, vamos preparar nosso ambiente gráfico utilizando o XFCE4.

Primeiro, abra o aplicativo **Termux:X11** que instalamos anteriormente.

Depois, volte ao Termux e execute:

```bash
termux-x11 :1 -xstartup "dbus-launch --exit-with-session xfce4-session"
```

Esse comando inicia o servidor X11 e carrega a sessão do XFCE4.
Caso tudo funcione corretamente, você verá a interface gráfica do XFCE4 no seu celular!
**Aviso: também esse comando tem que ser sempre executado quando você entrar no Termux sem ele estar aberto. Então salva ele e algum lugar pra usar depois.**

---

## Quarto Passo: Finalizar e testar

Pronto! Seu ambiente Termux está configurado.

Agora você pode experimentar o terminal, navegar pelos diretórios, instalar pacotes e utilizar aplicações gráficas através do X11.

Lembre-se: o Termux utiliza o kernel do Android. O XFCE4 é apenas o ambiente gráfico executado sobre ele.

Parabéns! Você concluiu a preparação do seu ambiente Linux no Android!

---

# E, denovo, muito obrigado por ver essa aula ᗜˬᗜ

E parabéns, você instalou o Linux, agora pode reclamar do Windows com certificado 👍️
Eu agradeço você que está assistindo essa aula, espero que você tenha entendido tudo perfeitamente. Os exercícios estarão disponíveis no Discord em algumas horas. Muito obrigado pessoal!
E se cuida.

![Tux](https://cdn.jsdelivr.net/gh/UmDevLiquido/Webcurso-de-Linux@main/aulas/assets/img/tux.png)