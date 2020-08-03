Welcome to the webscodigos wiki!

**CLONEZILLA**

# TUTORIAL DE COMO INSTALAR :

## O que é O Clonezilla Live?

é uma pequena distribuição inicializável do GNU / Linux para computadores baseados em x86 / amd64 (x86-64).

### No Windows:

### Como instalar O Clonezilla Live?

Para instalar o Clonezilla live, as etapas básicas são baixar o Clonezilla Live pré-compilado e colocá-lo em uma mídia de inicialização (CD, unidade flash USB ou disco rígido USB). Dois tipos de arquivos estão disponíveis, iso e zip. O primeiro é para CD, o último é para unidade flash USB.


### Como instalar o Clonezilla no USB?

Baixo o app rufus 3.11 e ao gerar a iso o app rufus solicitará para baixar dois arquivos para poder gerar a iso corretamente baixe os dois arquivos e depois adicione os dois arquivos ao seu dispositivo (pendrive ou flash-drive).

Só então poderá gerar a iso transformando-a em bootável.

## Como usar o Clonezilla depois de instalado?

Aqui está uma captura de tela do menu de inicialização do Clonezilla Live:

![Clonezilla](https://clonezilla.org/clonezilla-live/doc/01_Save_disk_image/images/ocs-01-bootmenu.png)

O primeiro é o modo padrão do Clonezilla Live. O padrão será o modo buffer de quadros com uma resolução de 800x600.
Existem mais modos que você pode escolher na 2ª opção "Outros modos do Clonezilla live", por exemplo, 1024X768 ou 640x480, se desejar, como mostrado aqui:

![clonezzila2](https://clonezilla.org/clonezilla-live/doc/01_Save_disk_image/images/ocs-01-b-sub-boot-menu.png)


A opção "Configurações padrão, KMS" é para você usar o KMS (Kernel Configuração do modo) para sua placa gráfica. Se você tiver algum problema para usar o modo buffer de moldura da sua placa gráfica, você pode tentar.
A opção "Clonezilla live (para a RAM. A mídia de inicialização pode ser removida posteriormente)" é a mesma função da 1ª, exceto quando a inicialização ao vivo do Clonezilla termina, todos os arquivos necessários são copiados para a memória. Portanto, você pode remover a mídia de inicialização (unidade flash CD ou USB).
Se você não precisar do ambiente chinês ou japonês ou se o computador apresentar problemas no modo buffer de estrutura, você poderá escolher o "Clonezilla Live (sem framebuffer)" a clonar no ambiente inglês.
A escolha, "Clonezilla live (modo à prova de falhas)", é para algo dar errado quando você não conseguir inicializar sua máquina, como o ACPI da sua máquina não é suportado no kernel.
Se você deseja inicializar o sistema operacional local no seu disco rígido, pode escolher o "Sistema operacional local no disco rígido (se disponível)". Essa é uma função extra na mídia de inicialização que não tem nada a ver com o Clonezilla Live.
A escolha, "FreeDOS", permite inicializar sua máquina no Free DOS . Essa é uma função extra na mídia de inicialização que não tem nada a ver com o Clonezilla Live.
A opção "Teste de memória usando o Memtest86 +" é para teste de memória usando o Memtest86 + . Essa é uma função extra na mídia de inicialização que não tem nada a ver com o Clonezilla Live.
A opção "Inicialização de rede via iPXE" é usada para executar uma inicialização de rede via iPXE. Se o seu computador não possui uma rede PXE, você pode usá-lo para inicializar a partir de uma rede. Essa é uma função extra na mídia de inicialização que não tem nada a ver com o Clonezilla Live.


Aqui escolhemos o modo 800x600, depois de pressionar Enter, você verá o processo de inicialização do Debian Linux:

![clonezilla3](https://clonezilla.org/clonezilla-live/doc/01_Save_disk_image/images/ocs-02-booting.png)
