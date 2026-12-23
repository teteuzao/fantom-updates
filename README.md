# Fantom OpenCodeEdition v1.3.0 — Descricao completa do programa

## Visao geral

O **Fantom OpenCodeEdition** e uma interface desktop Windows (win32, WinForms, C#/.NET Framework 4.x) para o **opencode**, o agente de programacao por IA que roda como servidor local. O Fantom nao reimplementa o opencode: ele instala, inicia, monitora e conversa com o servidor do opencode pela API/SSE, e por cima disso entrega uma experiencia completa de uso no dia a dia: chat proprio, gerenciamento de sessoes, fila de mensagens, permissoes automaticas, provedores/modelos, troca automatica de IP via Cloudflare WARP, navegador embutido com automacao e atualizacao automatica por GitHub.

O programa e distribuido como **um unico executavel** (`FantomOpenCodeEdition_<versao>.exe`) protegido com ConfuserEx 1.6.0, com todos os recursos embutidos: icone, logo, som de notificacao, o assembly do navegador (`FantomBrowser.dll`) e as DLLs do WebView2 viajam dentro do proprio exe e sao carregadas em memoria.

Versao atual: **1.3.0** (`fonte/versao.txt`, `P.Version`, `fonte/notas-versao.txt`).

## Arquitetura interna

- **`fonte/StudioCore.cs`** — nucleo: caminhos e estado, pool de IPs, configuracao (`Cfg`), utilidades, rede/download, atualizacao (`Updater`), WARP, agente `lowkeyy` (`AgentPack`), permissoes no `opencode.jsonc` (`Guard`), credenciais/catalogo de provedores (`AuthStore`, `ModelRegistry`), instalacao e operacao do opencode (`Oc`), servidor local (`Srv`, `WarmServer`) e cliente da API/SSE (`Api`).
- **`fonte/StudioUi.cs`** — todos os controles desenhados a mao: botoes arredondados, menus, composer, anexos, bolhas/mensagens com markdown e blocos de codigo, painel de atividade, telas de configuracao, provedores, atualizacao, boot, sobre, diagnostico e toasts.
- **`fonte/StudioMain.cs`** — a janela principal e toda a orquestracao de sessoes: lista de conversas, chat, fila, envio/steer/abort, retry automatico, permissoes, perguntas do agente, troca de IP e boot.
- **`fonte/StudioBrowser.cs` + `fonte/StudioBrowserPack.cs`** — navegador embutido (WebView2) e a automacao: tela secundaria web, tela secundaria de aplicativos, automacao de DOM, cliques sem mouse, digitacao, captura de tela.
- **`fonte/Themes.cs` + `fonte/ThemeAnim.cs`** — 10 temas de interface e animacoes.
- **`fonte/LocalOnly.cs`** — trava de maquina do build ADM (`MachineGuid`).
- **`fonte/build.bat` / `fonte/build_adm.bat` / `fonte/protect.bat`** — compilacao em 2/3 estagios (base -> navegador -> exe final com recursos embutidos), protecao ConfuserEx e atualizacao de manifesto/changelog.
- **`ferramentas/update_fantom.bat`** — publicacao no GitHub (`teteuzao/fantom-updates`): apaga exes antigos do repo, envia o exe mais novo e o manifesto, confere raw/API e agora tambem cria/atualiza o **release** da versao com o exe anexado.

## Fluxo de inicializacao (boot)

1. Checa instancia unica (o cliente usa `FantomOpenCodeEdition-SingleInstance`; o ADM usa `FantomADM-SingleInstance`, entao os dois rodam juntos).
2. Carrega `%LOCALAPPDATA%\opencode-launcher\launcher.cfg` e aplica tema, modelo, agente, variante, aprovacao automatica, idioma forcado, cor de bolha, tentativas de IP e espera do WARP.
3. Verifica se existe uma instalacao valida do `opencode`; se nao existir, baixa e instala automaticamente o binario (versao alvo registrada em `cli-version.txt`, zip de `opencode.ai` ou dos releases oficiais no GitHub, extraido para `%LOCALAPPDATA%\opencode\bin` e com a marca de "veio da internet" removida).
4. Prepara o agente **lowkeyy**: baixa/atualiza `lowkeyy.md` para `%USERPROFILE%\.config\opencode\agents` e injeta as permissoes no `opencode.jsonc` (inclui aprovacao de `*` respeitando areas sensiveis do Windows e `compaction.auto=false`, `share=disabled`).
5. Atualiza o catalogo de modelos (models.opencode.ai e models.dev como reserva) e grava no cache do opencode.
6. Sobe (ou reaproveita) o servidor local do opencode: procura servidor ja anunciado em `serverport.txt` (cliente e ADM compartilham o mesmo processo/servidor e o mesmo banco), inicia com proxy `127.0.0.1:40000` quando o WARP esta ativo, usa um banco SQLite unico e gerencia o ciclo de vida do processo.
7. Se o WARP nao estiver instalado, oferece/instala automaticamente; conecta em modo proxy e passa a monitorar o IP de saida.
8. Verifica atualizacoes do proprio Fantom (silencioso a cada 10 min e manual pelo menu) e abre a janela principal.

## Interface principal

- **Barra de titulo** com marca (`Fantom` / `FantomADM vX`), botao de menu (`=`), painel lateral retratil, indicador de IP, indicador do WARP, hover/pressed animados e barra de rolagem propria.
- **Painel lateral**: pasta de trabalho atual (clicavel), botao `+ nova conversa`, lista de conversas (com renomear/apagar) e busca/ordenacao; conversas rodando ganham indicador de atividade.
- **Cabecalho da sessao**: titulo da conversa (auto-corrigido para pt-BR quando o servidor gera titulo em outro idioma), menu `...` (renomear, copiar conversa, salvar .md, apagar), botao de ir ao fim da conversa e contador de contexto/tokens.
- **Chat**: renderizacao de mensagens com markdown, blocos de codigo com botao de copiar, chips de anexos, cabecalhos de ferramenta (tool calls) com icone/duracao, painel de atividade com log de execucao de ferramentas, secoes de raciocinio, status de geracao ("thinking..."), custo e tokens.
- **Composer**: caixa de texto com anexos (imagens, videos, arquivos — com miniatura, preview e remocao), envio com Enter, `Alt+Enter` joga na fila, menu de contexto da mensagem enviada (copiar texto, adicionar a fila, editar e reverter, interromper resposta).
- **Fila por sessao**: varias mensagens enfileiradas, editaveis, com botoes de forcar/cancelar; a fila anda sozinha quando o turno termina; limite com aviso.
- **Steer**: permite mandar uma mensagem no meio de um turno em andamento (quando o servidor suporta), com fallback para novo turno.
- **Retry automatico**: falhas de API/reposta vazia/interrompida reenviam o mesmo prompt com backoff e limite de tentativas; contexto estourado bloqueia retries, tenta compactacao e libera o ciclo em envio manual ou compactacao bem-sucedida.
- **Permissoes**: quando o agente pede permissao, aparece um cartao com "permitir", "sempre" e "recusar"; com aprovacao automatica ligada (padrao), libera sozinho, exceto alvos sensiveis do sistema Windows (Windows, Program Files, ProgramData, registro, `reg`, `schtasks`, `bcdedit`, `diskpart`, `netsh`, `wmic`, `takeown`, `icacls`, `format`).
- **Perguntas do agente (tool `question`)**: janela propria com opcoes e resposta personalizada; o restante entra em fila.
- **Notificacoes**: toasts internos e som `ding.wav` quando a janela nao esta focada.
- **Menu principal**: Nova conversa (Ctrl+N), Anexar arquivos (Ctrl+O), Copiar conversa inteira, Salvar conversa em .md, Abrir pasta de trabalho, Navegador embutido, Tela secundaria web (automacao), Mostrar navegador de automacao, Tela secundaria apps (clique sem mouse), Conversor PNG->ICO, Trocar IP, Limpar cooldowns do pool de IPs, Reiniciar servidor, Baixar/atualizar agente lowkeyy, Mostrar/ocultar painel, Configuracoes, Temas, Sobre, Verificar atualizacoes, Diagnostico, Redefinicao completa.
- **Configuracoes** (`launcher.cfg`): modelo padrao, agente, aprovacao automatica de permissoes, idioma forcado das respostas (padrao pt-BR, injetado na primeira mensagem de cada conversa), tentativas para achar IP livre, espera do WARP, troca automatica de IP ao estourar cota (padrao ligada), cor da bolinha e tema.
- **Temas**: Fantom, Neon Noturno, Dia Vivo, Azul Noturno, Jamie, Solar Flare, Primavera, Aurora, Luz Bela e Black.
- **Diagnostico e manutencao**: tela de diagnostico, console de logs (`app.log`, `server.log`), console detalhado, redefinicao completa (limpa cache/estado e reinicia servidor) e tela "Sobre".

## Provedores, modelos e agentes

- Le credenciais do opencode (`%USERPROFILE%\.local\share\opencode\auth.json`) e o catalogo remoto de modelos; permite adicionar provedores e chaves de API pela janela de provedores e criar provedor local com `baseUrl` propria.
- Seletores persistentes de **modelo**, **agente** e **nivel de raciocinio** (variante) na barra da sessao; a lista de agentes inclui o `lowkeyy` e os agentes configurados no opencode.
- O agente `lowkeyy` e mantido pelo Fantom (`AgentPack.Refresh`), com download em tres tentativas e copia para a pasta de agentes do opencode.

## Troca automatica de IP (Cloudflare WARP)

- O WARP e instalado automaticamente quando ausente (MSI oficial da Cloudflare) e conectado em modo proxy (`127.0.0.1:40000`); o servidor do opencode sobe com `HTTP_PROXY`/`HTTPS_PROXY` apontando para esse proxy.
- O IP de saida e verificado por trace da Cloudflare; o pool de IPs (`ip-pool.txt`) registra uso, cota e cooldown por IP.
- Quando o provedor responde limite/cota (ex.: `429`, `Free usage exceeded`, `subscribe to Go`, `usage exceeded`), o IP entra em cooldown pelo retry-after (ou 60 min) e o app dispara a **rotacao automatica**: desconecta/conecta o WARP procurando IP diferente, reinicia o servidor com o IP novo e **reenvia o ultimo prompt** automaticamente (abortando o retry antigo). Se o IP novo tambem estourar a cota, aplica backoff de 15/30/45/60s para nao queimar o pool.
- Troca manual pelo chip de IP ou menu "Trocar IP"; "Limpar cooldowns do pool de IPs" libera todos os IPs; o numero de tentativas e a espera do WARP sao configuraveis.
- O chip de status mostra o IP atual e o estado do WARP; o chip de IP abre a lista/estado do pool.

## Navegador embutido e automacao web (tela secundaria)

- Navegador WebView2 embutido (modo normal) e modo **automacao** (`Tela secundaria web`), que abre uma janela separada para testar sites e aplicativos web sem sair da tela principal.
- Barra de automacao: campo de seletor/texto, **clicar** (por seletor CSS ou por texto do elemento), **preencher** (valor + eventos `input`/`change`), campo de **JavaScript** e **executar**, **capturar** (PNG salvo em `Downloads\FantomTestes`), **listar** (elementos clicaveis da pagina em janela propria) e **atras** (roda em segundo plano sem parar a automacao).
- **Ocultar/mostrar**: o botao "ocultar" manda a janela para fora da tela e tira da barra de tarefas; o WebView2 continua renderizando, então cliques, preenchimentos, JS e capturas continuam funcionando. "Mostrar", o menu do navegador ou o menu do Fantom ("Mostrar navegador de automacao") trazem a janela de volta sem recarregar a pagina, preservando o estado do teste.
- Tudo e executado no DOM via `ExecuteScriptAsync`; o mouse e o teclado do usuario nao sao tomados.

## Tela secundaria de aplicativos (clique sem mouse)

- Lista as janelas abertas do Windows (`EnumWindows`) em um painel proprio.
- Acoes por janela: **clique por coordenada** via `PostMessage` (nao move o cursor), com opcao de **clique real** (`SetCursorPos` + `mouse_event`) para aplicativos que ignoram mensagens sinteticas (Chromium/Electron), **digitar** (WM_CHAR ou, no modo real, clipboard + Ctrl+V), **capturar** PNG via `PrintWindow` para `Downloads\FantomTestes`, **focar**, **fechar o alvo**, **mover para fora da tela** (-3200,-3200) e **restaurar**.

## Atualizacao automatica

- O Fantom le o manifesto `fantom-version.txt` (padrao: raw do repo `teteuzao/fantom-updates`, branch `main`; pode ser sobrescrito por `%LOCALAPPDATA%\opencode-launcher\update-url.txt`). O manifesto tem `version=`, `exe=`, `notes=` e `sha256=`; a versao vale pelo nome do arquivo.
- O download do exe e conferido por SHA256 e assinatura PE (MZ/PE) antes de qualquer troca.
- A troca e feita por um script `.cmd` temporario que espera o app fechar, substitui o exe, valida e reabre a versao nova; o exe antigo e apagado.
- Verificacao silenciosa a cada 10 minutos enquanto o app esta aberto + verificacao manual no menu, com tela de notas e progresso de download.
- Se nao existir manifesto valido, cai para a listagem de releases/conteudo do repo GitHub e escolhe o exe de versao mais nova.

## Cliente x ADM

- **Cliente** (`FantomOpenCodeEdition_<versao>.exe`): build normal (`fonte\build.bat`), gera somente em `update-fantom\`, e o canal de publicacao/atualizacao (manifesto, changelog, release).
- **ADM** (`FantomOpenCodeEdition_ADM_<versao>.exe`): build do dono (`fonte\build_adm.bat`), gera somente em `programa ADM\`, definido com `LOCALONLY` + `NOUPDATE`: nao atualiza sozinho, e travado no `MachineGuid` desta maquina (`LocalOnly.cs`), titulo "FantomADM v<versao>", usa a chave de instancia propria e compartilha o mesmo servidor/banco do opencode com o cliente. Nunca entra no manifesto, changelog, `update-mensagem.txt` ou release.
- Os dois builds usam a mesma versao (`fonte\versao.txt`).

## Dados e caminhos

- `%LOCALAPPDATA%\opencode-launcher\`: `launcher.cfg`, `lastfolder.txt`, `lastip.txt`, `ip-pool.txt`, `lastsession.txt`, `serverport.txt`, `server.log`, `app.log`, `update-token.txt`, `update-url.txt`.
- `%USERPROFILE%\.local\share\opencode\`: dados do opencode (inclui `auth.json`); `%USERPROFILE%\.local\state\opencode\`: estado/servico; `%USERPROFILE%\.cache\opencode\`: cache; `%USERPROFILE%\.config\opencode\`: `opencode.jsonc` e `agents\lowkeyy.md`.
- `sistema%\Downloads\FantomTestes` (pasta Downloads do usuario): capturas PNG feitas pela automacao.
- `%TEMP%\opencode-studio`: arquivos temporarios (scripts de update etc.).

## Ciclo de publicacao (manual, so o dono)

1. `fonte\build.bat` — compila o build normal, protege com ConfuserEx e atualiza manifesto (`ferramentas\fantom-version.txt` e `update-fantom\fantom-version.txt`) e changelog (`fonte\notas-versao.txt`, `update-mensagem.txt`, `fantom-update-<versao>.txt`).
2. `ferramentas\troca-exe.bat` — copia o exe de `update-fantom\` para `programa\` (quando essa pasta existe) guardando os antigos em `backups\`.
3. `ferramentas\update_fantom.bat` — publica no repo `teteuzao/fantom-updates` (apaga exes antigos, envia manifesto e exe), confere API/raw e **cria ou atualiza o release `v<versao>` no GitHub com o exe anexado como asset**. Procura token e exe em `..\update-fantom`, na propria pasta e em `..\programa`; le `update-mensagem.txt` para o texto do commit, do manifesto (`notes=`) e do release.

## Observacoes

- Todo o estado de configuracao fica em texto simples; o programa nao depende de banco proprio.
- A execucao do opencode e sempre local; o Fantom apenas orquestra o processo e a API HTTP/SSE do servidor.
- O arquivo de auditoria (`docs\NOTAS_AUDITORIA.txt`) registra cada sessao de alteracao, builds, hashes e pendencias.
