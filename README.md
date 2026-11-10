# Bean

Bean é um aplicativo leve de compartilhamento de arquivos em rede local, desenvolvido para enviar arquivos entre dispositivos conectados à mesma rede. Quando é necessário acesso remoto, ele também pode criar um link público temporário e seguro utilizando o ngrok.

![Interface do Bean](https://github.com/user-attachments/assets/da013b36-526d-416f-ba67-75a74f8ec10d)

## Instalação

### Windows

Baixe o instalador **`Bean-Setup-1.2.4.exe`** na [versão v1.2.4](https://github.com/vxncius-dev/Bean/releases/tag/v1.2.4) e execute-o para instalar o Bean. O instalador também cria um atalho no Menu Iniciar e, opcionalmente, na Área de Trabalho.

Após instalar, abra o aplicativo e utilize o endereço ou o QR Code exibidos para se conectar a partir de outro dispositivo.

### Android

Baixe o **`Bean-v1.2.2.apk`** na [versão v1.2.2](https://github.com/vxncius-dev/Bean/releases/tag/v1.2.2) e instale no seu dispositivo Android (Ativar instalação de fontes desconhecidas). A versão 1.2.4 atualiza o aplicativo Windows; o APK continua na versão 1.2.2.

O app Android permite:
- Enviar e receber arquivos pela rede local
- Escanear QR Code para conexão rápida
- Acessar remotamente via túnel Ngrok
- Armazenamento seguro de tokens criptografados

## Funcionalidades

- **Rede local:** Compartilhe arquivos sem internet, apenas conectado ao mesmo Wi-Fi
- **QR Code:** Conecte dispositivos escaneando o QR Code exibido no app
- **Túnel remoto:** Crie links HTTPS temporários via ngrok para acesso fora da rede
- **Multiplataforma:** Disponível para Windows e Android

## Acesso remoto

Abra as Configurações, cole seu authtoken do ngrok e inicie o túnel. O Bean atualizará o endereço e o QR Code exibidos para o link HTTPS gerado. Ao encerrar o túnel, o aplicativo retorna automaticamente ao endereço da rede local.

## Licença

O Bean é um software proprietário. Consulte [LICENSE](LICENSE.md) para os termos da licença e [TERMS](TERMS.md) para os Termos de Uso.
