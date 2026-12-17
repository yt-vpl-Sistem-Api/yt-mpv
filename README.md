# yt-mpv

Player de terminal que pesquisa e toca vídeos e áudios do YouTube (e arquivos locais) com o **mpv**, com uma interface que mostra a fila de reprodução. Tem sistema de plugins que pode alterar o player em tempo real.

Repositório: https://github.com/yt-vpl-Sistem-Api/yt-mpv

## Versões

| Versão | Linguagem | Para quem é |
|---|---|---|
| **JavaScript** (v3.0.0) | Node.js | Uso rápido, sem compilar. Mais recente. |
| **Rust** (v3.0.0, `yt-mpv-rs`) | Rust | Versão focada em usar pouca memória. |
| **C++** (v3.0.0) | C++ | Versão original, com plugins que se comunicam com a interface em tempo real. |

As três versões são compatíveis entre si: os plugins e os clientes (SDKs e a interface em Python) funcionam em todas, sem alteração. A versão JavaScript e a Rust não têm host/join (`-add-host` / `-join-host`).

Baixe os binários prontos na página de [Releases](https://github.com/yt-vpl-Sistem-Api/yt-mpv/releases).

## Versão JavaScript (Node.js)

Reescrita em JavaScript do yt-mpv, com as mesmas opções, comandos, tela e protocolos das outras versões. Não tem dependências npm: só a biblioteca padrão do Node. A tela é feita com sequências ANSI, sem ncurses.

### Instalação

Requisitos: Node.js 18+. Em tempo de execução: `mpv` e `yt-dlp`. Só para plugins nativos (`.cpp`/`.so`): um compilador C (`cc`, `gcc` ou `clang`, ou `YTMPV_CC`) e um compilador C++ (`c++`, ou `YTMPV_CXX`).

```sh
./bin/yt-mpv -h          # roda direto da pasta
make install             # instala em ~/.local/bin/yt-mpv (ou PREFIX=/usr/local)
npm install -g .         # alternativa com npm
make test                # testes de integração com mpv e yt-dlp simulados
```

No Termux:

```sh
pkg install nodejs mpv yt-dlp clang make
```

### Uso

```sh
yt-mpv "lofi*repeat=1*volume=60,jazz*random=10"   # opções por item depois de '*'
yt-mpv -s lofi -shuffle -loop -no-video
yt-mpv --file-type "mp3|mp4"
yt-mpv --playlist-start lista.json
yt-mpv -get-link -s "lofi,jazz"                   # só lista, não toca
yt-mpv -s lofi -playlist-set lista.json           # grava a fila, não toca
yt-mpv --keep-alive                               # fica aberto esperando comandos
```

Opções por item, depois de `*`: `repeat volume speed mute pause id random seek end clip=a-b rs nr nmr alt channel`.

Opções desconhecidas não geram erro: elas são entregues aos plugins em `item["extra"]`.

`repeat=N` significa N repetições **extras**, além da reprodução normal.

### Teclas

| Tecla | Ação |
|---|---|
| `1` / `2` | volume |
| `3` / `4` | seek |
| `5` / `6` | velocidade |
| espaço | pausa |
| `n` / `v` | próximo / anterior |
| `m` | mudo |
| `j` / `k` / `l` | legendas |
| `u` | redesenha a tela |
| setas | buscar |
| `:` | abre a linha de comandos |
| `q` / `Q` | sai |

As teclas podem ser remapeadas com `-keys '{"quit":"x"}'` ou com `key quit x` durante a execução.

### Controle em tempo real

Tudo é um comando. Você pode digitá-lo após `:`, enviá-lo de outro terminal com `yt-mpv --send "comando"` ou de um script, ou usá-lo a partir de um plugin.

Comandos: `add addnext queue remove move clear shuffle skip prev jump pause mute volume speed seek sub loop keepalive unique set get mpv key bind unbind keys config save history status plugin help`.

Playlists: `playlist save|load|add|remove|list|delete`. Por exemplo, `playlist add estudo lofi*repeat=1,jazz` pesquisa e grava os itens no arquivo.

Exemplos:

```
volume +10
addnext rock*random=5
bind x seek +30
config render_limit 480
mpv ["show-text","oi"]
```

O arquivo `~/.yt-mpv/configs/config.json` é recarregado ao ser salvo. Chaves aceitas incluem `keys`, `render_limit`, `volume`, `prefetch`, `mpv_options` e `cxx`.

### Interface em Python (opcional)

`ui/yt-mpv-ui.py` é a mesma tela, escrita em Python com `curses`, como cliente do player:

```sh
python3 ui/yt-mpv-ui.py "lofi,jazz" -loop      # inicia o player sem UI e abre a tela
python3 ui/yt-mpv-ui.py --attach [PID]         # conecta a um yt-mpv já rodando (ex.: com --keep-alive)
```

Ela usa os comandos `snapshot` e `press <tecla>`, então teclas remapeadas, binds e plugins funcionam.

### Plugins

Ficam em `~/.yt-mpv/plugins/` e são recarregados ao salvar o arquivo. O manual completo está em [MANUAL-PLUGINS.md](MANUAL-PLUGINS.md).

* **Nativo (C++)**: arquivo `.cpp` (compilado em segundo plano, sem parar o player; se falhar, o plugin antigo continua) ou `.so`. Dentro do player, `plugin new nome` cria um modelo. SDK em `~/.yt-mpv/sdk` (`yt-mpv --init-sdk`). Exemplo: `plugins-exemplo/hello.cpp`.
* **Script** (Python, sh, Node etc.): fala JSON por linhas, e o `ytmpv.py` do SDK cobre o protocolo. Exemplo: `plugins-exemplo/limitador.py`.
* **Playlists**: `plugins-exemplo/playlist.py`. Copie para `~/.yt-mpv/plugins/` e autorize com `plugin allow playlist`. Comandos: `:playlist save|load|add|remove|list <arquivo>`. Nomes simples ficam em `~/.yt-mpv/playlists/`.

Eventos de notificação: `start plugins_loaded loaded queue_changed play file_loaded end_file tick property config_changed plugin_loaded plugin_unloaded quit`.

Filtros, que podem alterar ou cancelar uma ação (`{"_cancel":true}` cancela): `resolve_before item_resolved item_before_play mpv_options key command`.

Um plugin pode registrar comandos, ligar teclas, mostrar widgets no canvas, alterar a configuração, escolher os eventos que recebe e conversar com outros plugins (`emit`).

**Permissões:** o plugin declara o que precisa (como `exec` ou `net`), e você autoriza na carga inicial ou com `plugin allow nome`.

**Atenção:** plugins não são sandbox. Eles têm acesso total ao sistema, então use apenas os que você confia.

### Como funciona

Tudo roda num único event loop: resolvedor (yt-dlp, com contrapressão `prefetch`), controlador (fila para o mpv), leitor do IPC do mpv, observador (hot-reload a cada 1 s), socket de controle e interface. Há um único mpv persistente (`--idle`), reiniciado se cair. Comandos lentos, como yt-dlp e compilação, rodam em processos filhos, então a tela não trava.

### Diferenças em relação à versão Rust

* **Plugins nativos**: o Node não carrega `.so` diretamente, então cada plugin nativo roda num pequeno processo-ponte em C (`src/native_host.c`), compilado automaticamente na primeira vez e guardado em `~/.yt-mpv/cache/bridge/`. A ABI C (`ytmpv_plugin.h`) é a mesma. Se um plugin nativo travar, só ele cai, e o player continua.
* **Sem desenho livre em ncurses** (`ytmpv_plugin_draw`): a interface usa ANSI. Use o canvas (`set_canvas`), que funciona para nativos e scripts. O player avisa se um plugin exportar `ytmpv_plugin_draw`.
* A pergunta de permissão (Y/N) aparece só na carga inicial. Depois disso, use `plugin allow nome`.
* O histórico é um JSON simples (`~/.yt-mpv/history.json`), como na versão Rust.

### Estrutura

`bin/yt-mpv` · `src/main.js` (opções) · `src/app.js` (núcleo, fila, comandos, socket de controle) · `src/plugins.js` (host de plugins) · `src/native_host.c` (ponte dos plugins nativos) · `src/mpv_ipc.js` (IPC do mpv) · `src/ui.js` (tela ANSI) · `src/util.js`.

Testes sem mpv e yt-dlp reais:

```sh
YTMPV_MPV=tests/fakes/mpv YTMPV_YTDLP=tests/fakes/yt-dlp bin/yt-mpv --no-ui lofi
```

## Versão Rust

Reescrita em Rust para usar menos memória, com as mesmas opções, comandos e protocolos da versão C++. Usa só a biblioteca padrão do Rust, sem crates externas.

```sh
make            # gera ./yt-mpv (Termux: pkg install rust make ncurses mpv yt-dlp)
make NO_UI=1    # sem a interface ncurses (só --no-ui, --send ou a interface Python)
make test       # testes unitários
make install    # ~/.local/bin/yt-mpv (ou PREFIX=/usr/local)
```

Requisitos: `rustc` e `cargo` (1.70+) e `ncursesw`. Em tempo de execução: `mpv` e `yt-dlp`.

Diferenças em relação à versão C++: o histórico é um JSON simples, a criptografia AES do Python foi removida (a chave ficava no código), e os plugins são carregados em ordem alfabética.

## Versão C++

Versão original do projeto. Os plugins podem se comunicar com a interface ncurses em tempo real, e há comandos para salvar e carregar listas de reprodução. Consulte a página de [Releases](https://github.com/yt-vpl-Sistem-Api/yt-mpv/releases) para baixar e o manual de plugins para detalhes.

## Licença

[Escolha a licença.]
