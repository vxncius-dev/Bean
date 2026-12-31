# Bean

Bean é um aplicativo leve de compartilhamento de arquivos entre Windows e Android. Envie e receba arquivos pela rede local, conecte-se por QR Code e utilize o ngrok para criar um link HTTPS temporário quando precisar de acesso remoto.

![Interface do Bean](https://github.com/user-attachments/assets/da013b36-526d-416f-ba67-75a74f8ec10d)

## Instalação

### Windows

Baixe o **[Bean-Setup-1.3.0.exe](https://github.com/vxncius-dev/Bean/releases/download/v1.3.0/Bean-Setup-1.3.0.exe)** e execute o instalador. Ele ocupa aproximadamente 4,86 MB e utiliza o NSIS para instalar o aplicativo e criar atalhos no Windows.

O Bean utiliza o runtime Microsoft Edge WebView2. Após a instalação, abra o aplicativo, autorize o acesso em redes privadas no Firewall do Windows e utilize o endereço ou o QR Code exibido para conectar outro dispositivo.

[Ver a versão 1.3.0](https://github.com/vxncius-dev/Bean/releases/tag/v1.3.0)

### Android

Baixe o **[Bean-v1.3.1.apk](https://github.com/vxncius-dev/Bean/releases/download/v1.3.1/Bean-v1.3.1.apk)** e instale-o no seu dispositivo Android, autorizando a instalação de fontes desconhecidas quando necessário.

O cliente Android 1.3.1 é compatível com o servidor Windows 1.3.0 e permite enviar, receber arquivos e escanear QR Codes para conectar-se pela rede local ou por túnel remoto.

### Atualizações no Android

A versão 1.3.1 introduz a verificação de atualizações ao abrir o aplicativo. Quando uma versão mais recente está disponível, o Bean exibe na home uma tela de atualização com as melhorias e correções publicadas no [manifesto](manifest.json).

O download do APK é feito pelo GitHub, com conferência do tamanho, SHA-256, identificação do pacote e assinatura antes de abrir o instalador do Android. A instalação depende da autorização do usuário nas configurações do dispositivo.

Os usuários de versões Android anteriores à 1.3.1 devem instalar o novo APK manualmente uma primeira vez.

## Arquitetura

A partir da versão 1.3.0, o aplicativo Windows utiliza uma nova arquitetura em Rust.

| Componente | Tecnologia |
| --- | --- |
| Aplicativo e gerenciamento de arquivos | Rust |
| Servidor HTTP | Axum e Tokio |
| Interface gráfica | HTML, CSS e JavaScript incorporados ao executável |
| Janela nativa | Tao, Wry e Microsoft Edge WebView2 |
| Acesso remoto | SDK Rust do ngrok |
| Armazenamento de tokens | SQLite e DPAPI do Windows |
| Instalador | NSIS |

O servidor assíncrono atende aos dispositivos conectados e realiza as transferências diretamente do disco em blocos de dados. A interface utiliza os arquivos HTML e CSS do Bean e se comunica com as funcionalidades nativas por uma ponte JavaScript. Os endpoints de gerenciamento do aplicativo ficam restritos à interface local autenticada.

## Melhorias da versão 1.3.0

- **Inicialização mais rápida.** O servidor Rust é iniciado diretamente pelo executável, e a janela aparece enquanto o WebView2 carrega a interface.
- **Uso eficiente de memória.** Uploads e downloads utilizam streaming, com limites de transferências simultâneas e liberação automática de recursos.
- **Gerenciamento consistente de arquivos.** Identificadores únicos, tratamento de nomes duplicados e remoção segura durante transferências.
- **Downloads confiáveis.** Gravação temporária antes de concluir o salvamento e suporte a intervalos de bytes para retomada de downloads.
- **Rede local aprimorada.** Detecção automática do endereço IPv4, uso exclusivo das portas e troca de porta sem interromper o servidor anterior quando a nova porta estiver ocupada.
- **Proteção de credenciais.** Tokens do ngrok protegidos pela DPAPI do Windows e armazenados localmente.
- **Servidor em segundo plano.** A bandeja do sistema permite manter o compartilhamento ativo após fechar a janela.

### Desempenho observado

Medições realizadas durante os testes da versão Windows 1.3.0.

| Métrica | Resultado |
| --- | --- |
| Resposta inicial do servidor | 110 ms |
| Abertura da janela | 635–797 ms |
| Interface interativa | Aproximadamente 3 segundos |
| Memória do servidor durante transferência de 128 MiB | 11–15 MiB |
| Tamanho do executável | 11,3 MB |
| Tamanho do instalador | 4,86 MB |

Os valores observados podem variar conforme o dispositivo e as condições de inicialização do WebView2. A medição de memória corresponde ao processo do servidor, executado sem a interface gráfica.

## Acesso remoto

Abra as Configurações, cole seu authtoken do ngrok e inicie o túnel. O Bean atualizará o endereço e o QR Code para o link HTTPS gerado. Ao encerrar o túnel, o aplicativo retorna automaticamente ao endereço da rede local.

## Licença

O Bean é um software proprietário. Consulte [LICENSE](LICENSE.md) para os termos da licença e [TERMS](TERMS.md) para os Termos de Uso.
