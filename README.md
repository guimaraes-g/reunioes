# Reuniões

Grava, transcreve e resume reuniões no Windows. O som é gravado e transcrito no seu PC, e nenhum participante novo aparece na chamada.

**[Baixar para Windows](https://github.com/guimaraes-g/reunioes/releases/latest)** (arquivo `Reunioes-…-instalador.exe`, 75 MB)

![Janela do Reuniões, com a agenda à esquerda e os convidados de uma reunião à direita](imagens/janela.png)

## O que ele faz

- Grava o seu microfone e o som do computador em canais separados, e marca no texto o que você disse e o que os outros disseram.
- Mostra um texto provisório durante a conversa e o definitivo quando a gravação termina.
- Importa arquivos de áudio e vídeo, e recebe gravações do celular por uma pasta do OneDrive, Google Drive ou Dropbox.
- Mostra as próximas reuniões do Google Agenda e do Outlook, avisa antes de começar e pode gravar sozinho.
- Resume a reunião com o Claude, se você quiser e tiver uma conta.

## Instalar

1. Baixe e abra o instalador. Ele vale só para o seu usuário e não pede administrador.
2. O Windows pode mostrar um alerta, porque o instalador ainda não tem assinatura digital. Clique em **Mais informações** e depois em **Executar assim mesmo**.
3. Informe o seu nome, teste o microfone e escolha o modelo de transcrição. O download começa em seguida.

Precisa de Windows 10 ou 11 de 64 bits.

| Modelo | Download | Quando usar |
|---|---|---|
| Rápido | 504 MB | Dia a dia e texto durante a reunião |
| Básico | 1,6 GB | Segunda opinião |
| Preciso | 2,3 GB, e 3,6 GB de memória livre ao transcrever | Texto que precisa sair melhor |

Para abrir, use `Ctrl+Alt+R`. Para começar ou parar uma gravação de qualquer programa, use `Ctrl+Alt+G`.

## Atualizar

O programa avisa quando sai uma versão nova. Em **Ajustes, Geral**, o botão **Atualizar** baixa o instalador desta página, confere o arquivo e abre a versão nova. Reuniões, ajustes e modelos continuam no lugar.

Para voltar a uma versão anterior, baixe o instalador dela em [Releases](https://github.com/guimaraes-g/reunioes/releases) e abra por cima.

## O que sai do seu PC

| Quando | O que sai | Para onde |
|---|---|---|
| Você aperta **Resumir** | O texto daquela reunião | Sua conta do Claude |
| Você conecta um calendário | O pedido de leitura da sua agenda | Google ou Microsoft |
| Você baixa um modelo | Só o pedido do arquivo | Hugging Face |
| O programa abre, se o aviso de versão estiver ligado | Só a consulta da versão | GitHub |

O áudio gravado fica no seu PC. Se você escolher uma pasta sincronizada para as reuniões, ela segue as regras do seu drive. Veja a [política de privacidade](https://reunioes-518823.web.app/privacidade.html).

Avise os participantes antes de gravar.

## Remover

Use Configurações do Windows, Aplicativos, Reuniões. As suas reuniões nunca são apagadas.

## Licença

O programa é gratuito. O código-fonte ainda não foi publicado. As licenças dos programas de terceiros que vão junto estão em [LICENCAS-DE-TERCEIROS.txt](LICENCAS-DE-TERCEIROS.txt) e na pasta `licencas` da instalação.

Achou um problema? Abra uma [issue](https://github.com/guimaraes-g/reunioes/issues). Não anexe gravações nem transcrições, porque a página é pública.
