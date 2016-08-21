#### Instalação do Ubuntu

Estes scripts foram feitos para o Ubuntu 16.04, contudo, é bem provavel que ele funcione para as outras versões. **No GAPH usar obrigatoriamente o Ubuntu 16.04** que pode ser baixado [aqui](http://www.ubuntu.com/download/desktop/). Instruções de como criar uma pendrive *bootável* podem ser encontradas [aqui](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-ubuntu)

Siga a instalação configurando como mostrado a baixo:

Tela de seleção de idioma. Selecione **English**.
<img src="https://rawgit.com/leoheck/gaph-os-scripts/master/doc/figs/install/screen-1.png" width="700px">

Tela de seleção de atualização. Deixem **tudo desmarcado**, será feito posteriormente.
<img src="https://rawgit.com/leoheck/gaph-os-scripts/master/doc/figs/install/screen-2.png" width="700px">

Tela de formatação de disco. Escolha *Something Else* para configuração manual.
<img src="https://rawgit.com/leoheck/gaph-os-scripts/master/doc/figs/install/screen-3.png" width="700px">

Tela de formatação manual. Formate como mostrado a baixo:
<img src="https://rawgit.com/leoheck/gaph-os-scripts/master/doc/figs/install/screen-4.png" width="700px">

Tela de localização. Clique no **Brasil**.
<img src="https://rawgit.com/leoheck/gaph-os-scripts/master/doc/figs/install/screen-5.png" width="700px">

Tela de configuração de teclado.
<img src="https://rawgit.com/leoheck/gaph-os-scripts/master/doc/figs/install/screen-6.png" width="700px">

Tela de configuração do user e host. PREENCHA CORRETAMENTE. 
**Criação de um usuário próprio de quem está instalando. Esse user terá permissões de sudo.**
**O nome da máquina é muito importate que esteja correto.**
<img src="https://rawgit.com/leoheck/gaph-os-scripts/master/doc/figs/install/screen-6.png" width="700px">

Pronto, é só esperar a instalação terminar.
Após reiniciar a máquina, execute o script de configuração para máquinas do GAPH:
```
sudo sh -c "$(curl -fsSL https://raw.githubusercontent.com/leoheck/gaph-host-config/master/configure.sh)"
```