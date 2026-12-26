# Reuniões

Grava, transcreve e resume reuniões no Windows, e leva o que ficou combinado para um quadro de tarefas. O som é gravado e transcrito no seu PC, e nenhum participante novo aparece na chamada.

**[Baixar para Windows](https://github.com/guimaraes-g/reunioes/releases/latest)** (arquivo `Reunioes-…-instalador.exe`, 75 MB)

![Uma reunião aberta no Reuniões, com a lista à esquerda, a transcrição no meio e o resumo à direita](imagens/janela.png)

<sub>As reuniões e as pessoas das imagens são fictícias.</sub>

## O que ele faz

- Grava o seu microfone e o som do computador em canais separados, e marca no texto o que você disse e o que os outros disseram.
- Mostra um texto provisório durante a conversa e o definitivo quando a gravação termina.
- Importa arquivos de áudio e vídeo e a transcrição do Teams em `.vtt`, e recebe gravações do celular por uma pasta do OneDrive, Google Drive, iCloud Drive, Dropbox ou de outro drive.
- Mostra as próximas reuniões do Google Agenda e do Outlook, avisa antes de começar, pode gravar sozinho e reconhece qual reunião você está gravando.
- Resume a reunião com o Claude, se você quiser e tiver uma conta.
- Separa as tarefas do resumo e acompanha cada uma em um quadro ou em um Gantt.
- Junta as reuniões do mesmo cliente ou projeto em temas.
- Funciona em português, inglês e espanhol.

## Novidades da 2.7

- **Reunião reconhecida.** O Gravar reunião encontra na agenda a reunião desta hora e já põe nome, convidados e temas.
- **Teams na sua gravação.** O `.vtt` do Teams entra na reunião que você gravou e dá nome a quem aparecia como Outros.
- **Três idiomas.** Português, inglês e espanhol nas telas, nos avisos e nos resumos.
- **Tutorial.** São seis passos depois da primeira configuração, e dá para refazer em **Ajustes, Geral**.
- **Tarefas com urgência.** O nível vai de 1 a 6 e sobe sozinho quando o prazo chega perto. Uma tarefa pode ter mais de uma pessoa, e um aviso por dia mostra as que vencem.
- **Resumo do seu jeito.** Você liga o Claude em três passos e edita as instruções que ele segue.
- **Armazenamento.** Uma tela mostra o espaço usado, exclui só o áudio de uma reunião e remove modelos.
- **Silêncios fora.** Eles saem sozinhos das gravações novas, e o original vai para a Lixeira do Windows. Dá para desligar.
- **33 temas de cores.** Você também cria os seus ou traz um do VS Code.

A lista completa de cada versão está em [Releases](https://github.com/guimaraes-g/reunioes/releases).

## Agenda e gravação

As próximas reuniões aparecem no alto da lista, com os convidados e a resposta de cada um. O botão **Entrar** abre a chamada. Com **Gravar sozinho quando eu entrar** marcado, a gravação começa junto.

![Reunião da agenda com o botão Entrar, o aviso, a gravação automática e os convidados](imagens/agenda.png)

Se você começar pelo **Gravar reunião**, o programa procura na agenda a reunião desta hora. Uma faixa mostra qual foi, e **Não é esta** desfaz. Na chamada que não estava na agenda, ele pergunta quem estava.

![Gravação com a faixa que mostra a reunião encontrada na agenda](imagens/reconhecida.png)

## Tarefas

### Do resumo para o quadro

O Claude separa as tarefas do resumo, com responsável e prazo. Você confere, corrige ou desmarca antes de elas entrarem no quadro.

![Lista de conferência com as tarefas sugeridas, quem faz e o prazo](imagens/conferir.png)

### Quadro

Crie as colunas que quiser e separe o quadro por tema, pessoa ou reunião. Com a tela dividida, você vê dois temas ao mesmo tempo e arrasta um cartão de um para o outro. O atalho é `Ctrl+J`.

![Quadro de tarefas com três colunas, a urgência e as pessoas de cada tarefa](imagens/quadro.png)

### Gantt

As mesmas tarefas em uma linha do tempo, por dias, semanas ou meses. A cor da barra mostra a urgência subindo até o prazo. Arraste as barras para mudar as datas e salve a folha em PDF.

![Gantt com as tarefas de dois temas, no tema claro](imagens/gantt.png)

## Aparência

Escolha um dos temas de cores ou crie o seu a partir de quatro cores, com a tela inteira mostrando o resultado. A ordem dos botões do alto, o espaçamento e o tamanho da letra também são seus.

![Criação de um tema de cores, com a tela já nas cores escolhidas](imagens/criar-tema.png)

## Instalar

1. Baixe e abra o instalador. Ele vale só para o seu usuário e não pede administrador.
2. O Windows pode mostrar um alerta, porque o instalador ainda não tem assinatura digital. Clique em **Mais informações** e depois em **Executar assim mesmo**.
3. Informe o seu nome, teste o microfone e escolha o modelo de transcrição. O download começa em seguida, e um tutorial curto mostra o resto.

Precisa de Windows 10 ou 11 de 64 bits. Não há versão para Mac, e as instruções para quem quiser fazer estão na [issue 3](https://github.com/guimaraes-g/reunioes/issues/3).

| Modelo | Download | Quando usar |
|---|---|---|
| Rápido | 504 MB | Dia a dia e texto durante a reunião |
| Básico | 1,6 GB | Segunda opinião |
| Preciso | 2,3 GB, e 3,6 GB de memória livre ao transcrever | Texto que precisa sair melhor |

Para abrir o programa, use `Ctrl+Alt+R`. Para começar ou parar uma gravação de qualquer programa, use `Ctrl+Alt+G`. As duas combinações podem ser trocadas em **Ajustes, Geral**.

## Atualizar

O programa avisa quando sai uma versão nova. Em **Ajustes, Geral**, o botão **Atualizar** baixa o instalador desta página, confere o arquivo e abre a versão nova. Reuniões, ajustes e modelos continuam no lugar.

Para voltar a uma versão anterior, baixe o instalador dela em [Releases](https://github.com/guimaraes-g/reunioes/releases) e abra por cima.

## O que sai do seu PC

| Quando | O que sai | Para onde |
|---|---|---|
| Você aperta **Resumir** | O texto daquela reunião | Sua conta do Claude |
| Você aperta **Levar tarefas para o quadro** | O resumo daquela reunião | Sua conta do Claude |
| Você liga o conector do Claude e faz uma pergunta | As reuniões e tarefas que ele ler para responder | Sua conta do Claude |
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
