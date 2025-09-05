<!--
| **Comece selecionando alguma das opções abaixo.** |
|--------------------|
|[**Como funciona?**](#)|
||
|[**Qual a função desse script?**](#)|
||
|[**Requisitos mínimos**](#)|
||
|[**Instalações necessárias**](#)|
||
|[**Fazendo a instalação**](#)|
|  **↳** [**Passo 1 - instalando a distribuição**](#)|
|  **↳** [**Passo 2 - iniciando a interface gráfica**](#)|
|  **↳** [**Passo 3 - finalizando o sistema**](#)|

<!--
h1
|[** **]()|
h1 alt
|**↳** [** **]()|
h2
|  **↳** [** **]()|
h3
|    **↳** [** **]()|
-->
![ForYou](https://img.shields.io/badge/-Criado_com_❤️-gray)

**Instale distribuições famosas dentro do ambiente Android e sem root.**

Este é um projeto que permite instalar distribuições Linux, como Ubuntu e Debian em dispositivos Android sem necessidade de root. O sistema é executado dentro do ambiente Termux e utiliza VNC para fornecer uma interface gráfica completa, sem modificar as configurações do Android.

Para garantir a confiança e segurança, nenhum sistema é hospedado no repositório - todos são baixados diretamente dos sites oficiais das distribuições. O código do instalador está completamente aberto para verificação


> [!NOTE]
> Esse script de instalação foi feito para dispositivos Android com a arquitetura ARM64

> [!IMPORTANT]
> Todo o sistema será execultado dentro do Termux e por não haver root, não irá modificar as configurações do Android. <br>
> Para garantir a confiança desse projeto, nenhum sistema é hopedado aqui, todos sào baixados diretamente no site oficial do sistema operacional.<br>
> O código desse instalador está totalmente aberto para que possa conferir cada arquivo.<br>

>[!WARNING]
> Esse instalador é testado várias vezes, e usa ferramentas oficiais para funcionar e garantir a segurança dos dados, mas caso você instale algum arquivo desconhecido e que contenha malware, não é garantido que não afete a memória interna do aparelho visto que mesmo que o malware execulte somente dentro da maquina virtual, o sistema pode ler e modificar os arquivos da memória interna. Só nã há a possibilidade de modificar arquivos protegidos de sistema como exemplo os da pasta `Android/data`.