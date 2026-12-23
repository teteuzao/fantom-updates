# Fantom OpenCodeEdition — o que e e como funciona

O **Fantom OpenCodeEdition** e um aplicativo para Windows que coloca uma interface completa e facil de usar em cima do **opencode**, o agente de programacao com IA. Voce conversa com a IA como em um chat normal, mas por tras o Fantom cuida de tudo: instala o opencode, liga o servidor local, conecta os modelos, organiza as conversas e mantem o programa sempre atualizado.

Versao atual: **1.3.0**.

## Como funciona

Ao abrir o programa, ele verifica se o opencode esta instalado e pronto. Se nao estiver, instala sozinho. Em seguida prepara o ambiente: agente de IA, permissoes, catalogo de modelos e conexao. Depois sobe o servidor local do opencode e abre a janela de conversa.

Voce escolhe uma pasta de trabalho, escolhe o modelo e o agente, e comeca a conversar. Cada conversa fica salva e pode continuar depois, inclusive varias conversas ao mesmo tempo. O trabalho do agente acontece sempre na pasta que voce escolheu.

O Fantom tambem cuida da conexao: quando o provedor limita o uso por IP, ele troca o IP automaticamente usando a Cloudflare WARP, reinicia o servidor com o IP novo e reenvia a ultima mensagem sozinho.

Quando sai uma versao nova, o programa avisa, baixa, confere a integridade do arquivo, troca o executavel e reabre atualizado.

## O que tem no aplicativo

### Conversas e chat
- Interface de chat com respostas formatadas, blocos de codigo com botao de copiar, anexos e visualizacao de imagens e videos.
- Lista de conversas com criar, renomear, apagar, copiar o texto todo e salvar a conversa em arquivo.
- Titulos de conversa organizados em portugues.
- Contador de contexto, tokens usados e custo da conversa.
- Anexar arquivos, imagens e videos direto na mensagem.
- Notificacao com som quando a janela nao esta em foco.

### Fila, controle e recuperacao
- Fila de mensagens: voce pode deixar varias mensagens prontas e o app envia uma por vez, podendo editar ou cancelar antes.
- Enviar uma mensagem no meio de uma resposta em andamento, quando o agente suporta.
- Interromper a resposta atual a qualquer momento.
- Editar e reverter mensagens ja enviadas.
- Reenvio automatico quando a API falha ou a resposta e interrompida, com espera crescente.
- Tratamento de contexto cheio, com compactacao e aviso para abrir nova conversa.

### Permissoes e interacao com o agente
- Quando o agente pede permissao para usar uma ferramenta, aparece a opcao de permitir, permitir sempre ou recusar.
- Aprovacao automatica opcional (ligada por padrao), mas areas sensiveis do sistema sempre pedem confirmacao.
- Janela para responder perguntas que o proprio agente faz durante o trabalho.

### Modelos, provedores e agentes
- Gerenciamento de provedores e chaves de API.
- Suporte a provedor local com endereco proprio.
- Catalogo de modelos atualizado automaticamente.
- Escolha de modelo, agente e nivel de raciocinio salvos para as proximas conversas.
- Agente **lowkeyy** incluido e mantido atualizado pelo proprio app.

### Troca de IP e conexao
- Instalacao e conexao automatica da Cloudflare WARP.
- Controle de IPs com registro de uso e tempo de espera por cota.
- Troca automatica de IP quando o provedor estoura o limite por IP, com reenvio da ultima mensagem.
- Troca manual de IP e opcao de limpar os bloqueios.
- Indicadores na tela mostrando o IP atual e o estado da conexao.

### Navegador embutido e automacao web
- Navegador embutido no proprio programa.
- Tela segundaria de automacao para testar sites e aplicativos web sem sair da tela principal:
  - clicar em elementos por seletor ou por texto;
  - preencher campos;
  - executar comandos JavaScript;
  - listar os elementos clicaveis da pagina;
  - capturar imagem da pagina em PNG;
  - continuar a automacao em segundo plano.
- Modo oculto: a janela pode sair da tela e da barra de tarefas enquanto o site continua carregado e a automacao continua funcionando. Ao mostrar de novo, a pagina esta do jeito que estava.

### Tela segundaria de aplicativos
- Lista as janelas abertas do Windows.
- Clicar dentro de outra janela sem tirar o mouse do lugar, com opcao de clique real para aplicativos que exigem.
- Digitar em outra janela.
- Capturar imagem de uma janela em PNG.
- Focar, fechar, mover uma janela para fora da tela e restaurar.

### Interface
- Visual escuro com 10 temas para escolher.
- Cor personalizada para as suas mensagens.
- Painel lateral com pasta de trabalho e conversas.
- Botao de acesso rapido ao final da conversa.
- Painel de atividade com o que o agente esta fazendo e registro de ferramentas usadas.
- Tela de configuracoes com todas as preferencias.
- Menu completo com todas as funcoes do programa.
- Tela de diagnostico com registros de erro para resolver problemas.
- Redefinicao completa para limpar o estado e comecar do zero.

### Atualizacao automatica
- O app verifica sozinho se existe versao nova.
- Mostra o que mudou e baixa o arquivo novo.
- Confere a integridade do arquivo antes de aplicar.
- Troca o executavel com seguranca e reabre na versao nova.
- Verificacao periodica enquanto o app esta aberto e tambem pelo menu.

### Versoes do aplicativo
- **Fantom OpenCodeEdition**: versao normal, com atualizacao automatica.
- **Fantom ADM**: versao pessoal do dono, sem atualizacao automatica, presa a maquina e que pode rodar junto com a versao normal, compartilhando o mesmo servidor e o mesmo banco de conversas.

## Em resumo

O Fantom OpenCodeEdition transforma o opencode em um aplicativo completo de conversa com IA para Windows: chat, arquivos, filas, permissoes, modelos, troca automatica de IP, automacao de sites e aplicativos, tudo em uma janela so, com atualizacao propria e interface em portugues.
