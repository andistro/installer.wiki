# Baixando o instalador

<a href="intent://#Intent;package=com.termux;scheme=termux;end">Abrir Termux</a>

A primeira etapa mais importante será a de instalar os aplicativos para o funcionamento do instalador. [Está listado aqui](https://github.com/andistro/app/wiki/Instala%C3%A7%C3%B5es-necess%C3%A1rias).

Após o Termux ter sido instalado no aparelho e iniciado, agora será a vez de baixar o arquivo que irá fazer o sistema funcionar no celular. Siga os passos abaixo:

1. Digite ou copie e cole o código abaixo no [Termux](intent://#Intent;package=com.termux;scheme=termux;end) e após, tecle enter (↵) para baixar o arquivo:
```bash
curl -O https://raw.githubusercontent.com/andistro/app/main/andistro > /dev/null 2>&1
```

2. Digite ou copie e cole o código abaixo no Termux para que o arquivo tenha permissão para funcionar:
```bash
chmod +x andistro
```
3. Digite ou copie e cole o código abaixo no Termux para que o arquivo seja iniciado:
```bash
./andistro
```

4. O arquivo irá finalizar as configurações necessárias e mostrará uma explicação de como instalar, desinstalar e iniciar os sistemas.

> [!NOTE]
> O arquivo detecta o idioma do sistema e irá iniciar em algum dos idiomas disponíveis a depender do seu sistema.

```bash
Use: andistro <comando> <opção> para seja feito a tarefa desejada.

Exemplo de comando que permite a instalação:

    andistro instalar debian

Exemplo de comando que permite a desinstalação:
   andistro desinstalar debian

Exemplo de comando que permite a inicialização:
   andistro iniciar debian

Comandos:
    atualizar    - atualiza todos os pacotes.
    instalar    - instala a opção escolhida.
    desinstalar - desinstala a opção escolhida.
iniciar     - inicializa a versão escolhida.

Opções:
    debian
    ubuntu
```

>[!NOTE]
> Caso digite o comando `andistro` sem nenhum acréscimo e tecle enter (↵), aparecerá um mini guia de como funciona. O mesmo também irá procurar uma atualização para se manter na última versão.