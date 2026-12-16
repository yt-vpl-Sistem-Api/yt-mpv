# yt-mpv

Player de terminal que pesquisa e toca vídeos e áudios do YouTube (e arquivos locais) usando o **mpv**, com uma interface ncurses que mostra a fila de reprodução. Tem um sistema de plugins que pode alterar o player em tempo real.

Repositório: https://github.com/yt-vpl-Sistem-Api/yt-mpv

## Versões

- **Rust (v3.0.0, `yt-mpv-rs`)**: versão mais recente, reescrita em Rust para usar menos memória. Mantém as mesmas opções, comandos, telas e protocolos da versão C++, então plugins e clientes antigos continuam funcionando. Não tem host/join (`-add-host` / `-join-host`).
- **C++ (v3.0.0)**: versão original. Os plugins se comunicam com a interface ncurses em tempo real.

## Recursos

- Pesquisa no YouTube e reprodução de arquivos locais, com filtro por extensão
- Fila de reprodução com opções por item (volume, repetição, velocidade, trechos e outras)
- Interface ncurses com título, fila e atalhos de teclado
- Comandos para controlar o player durante a reprodução, tanto pelo teclado quanto por outro terminal ou script
- Playlists salvas em arquivo JSON
- Plugins nativos (C++) e de script (Python, sh, Node, Ruby, Perl, Lua)
- Interface opcional em Python, como cliente do player

## Requisitos

Rust (versão 2 ou superior do `cargo` com Rust 1.70+) e ncursesw para compilar. Em tempo de execução: `mpv` e `yt-dlp`. Um compilador C++ (`g++` ou `clang++`) só é necessário se você usar plugins `.cpp`.

No Termux:

```sh
pkg install rust make ncurses mpv yt-dlp
```

## Instalação

```sh
git clone https://github.com/yt-vpl-Sistem-Api/yt-mpv.git
cd yt-mpv
make            # gera ./yt-mpv
make install    # instala em ~/.local/bin/yt-mpv (ou PREFIX=/usr/local)
```

Opções de compilação:

- `make NO_UI=1`: sem a interface ncurses embutida. Só funciona com `--no-ui`, `--send` ou a interface Python. Não precisa de ncurses.
- `make test`: roda os testes unitários.

Você também pode baixar os binários prontos na página de [Releases](https://github.com/yt-vpl-Sistem-Api/yt-mpv/releases).

## Uso

```sh
yt-mpv "lofi*repeat=1*volume=60,jazz*random=10"   # itens separados por vírgula; opções por item depois de *
yt-mpv -s lofi -shuffle -loop -no-video           # pesquisa e toca
yt-mpv --file-type "mp3|mp4"                      # filtra arquivos locais por extensão
yt-mpv --playlist-start lista.json                # carrega uma playlist
yt-mpv -get-link -s "lofi,jazz"                   # só lista os links, sem tocar
yt-mpv -s lofi -playlist-set lista.json           # grava a fila em arquivo, sem tocar
yt-mpv --keep-alive                               # fica aberto esperando comandos
```

### Opções por item

Vão depois de `*` em cada item: `repeat`, `volume`, `speed`, `mute`, `pause`, `id`, `random`, `seek`, `end`, `clip=a-b`, `rs`, `nr`, `nmr`, `alt`, `channel`.

Opções desconhecidas não dão erro. Elas são entregues aos plugins em `item["extra"]`.

`repeat=N` significa N repetições **extras**, além da reprodução normal.

### Teclas

| Tecla | Ação |
|---|---|
| `1` / `2` | volume |
| `3` / `4` | avançar / voltar |
| `5` / `6` | velocidade |
| espaço | pausa |
| `n` / `v` | próximo / anterior |
| `m` | mudo |
| `j` / `k` / `l` | legendas |
| `u` | redesenha a tela |
| setas | buscar no vídeo |
| `:` | abre a linha de comandos |
| `q` / `Q` | sai |

As teclas podem ser remapeadas com `-keys '{"quit":"x"}'` ou com o comando `key quit x` durante a execução.

### Controle em tempo real

Tudo é um comando. Você pode digitar após `:` na interface, enviar de outro terminal com `yt-mpv --send "comando"` ou de um script.

Comandos disponíveis: `add`, `addnext`, `queue`, `remove`, `move`, `clear`, `shuffle`, `skip`, `prev`, `jump`, `pause`, `mute`, `volume`, `speed`, `seek`, `sub`, `loop`, `keepalive`, `unique`, `set`, `get`, `mpv`, `key`, `bind`, `unbind`, `keys`, `config`, `save`, `history`, `status`, `plugin`, `help`.

Exemplos:

```
volume +10
addnext rock*random=5
bind x seek +30
config render_limit 480
mpv ["show-text","oi"]
```

Alterações em `~/.yt-mpv/configs/config.json` são recarregadas ao salvar o arquivo. Chaves aceitas incluem `keys`, `render_limit`, `volume`, `prefetch`, `mpv_options` e `cxx`.

### Playlists

```
playlist save|load|list|delete <nome>
playlist add <nome> <itens>
playlist remove <nome> <parâmetros>
```

Exemplo: `playlist add estudo lofi*repeat=1,jazz` pesquisa os itens e os grava no arquivo. Nomes simples ficam em `~/.yt-mpv/playlists/`. O formato é o mesmo de `--playlist-start`.

## Interface em Python (opcional)

`ui/yt-mpv-ui.py` é a mesma tela ncurses, escrita em Python com `curses`:

```sh
python3 ui/yt-mpv-ui.py "lofi,jazz" -loop      # inicia o player e abre a tela
python3 ui/yt-mpv-ui.py --attach [PID]         # conecta a um yt-mpv já rodando (ex.: com --keep-alive)
```

Ela usa os mesmos comandos e teclas. Não tem desenho livre de plugins.

## Plugins

Os plugins ficam em `~/.yt-mpv/plugins/` e são recarregados ao salvar o arquivo. O manual completo está em [MANUAL-PLUGINS.md](MANUAL-PLUGINS.md).

- **Nativos (C++)**: arquivos `.cpp` (compilados em segundo plano, sem parar o player) ou `.so`. `plugin new nome` cria um modelo dentro do player. Exemplo: `plugins-exemplo/hello.cpp`.
- **Script**: qualquer linguagem que fale JSON por linhas. O SDK `ytmpv.py` cobre o protocolo. Exemplo: `plugins-exemplo/limitador.py`.
- **Playlists**: `plugins-exemplo/playlist.py`. Copie para `~/.yt-mpv/plugins/` e autorize com `plugin allow playlist`.

Um plugin pode registrar comandos, ligar teclas, mostrar widgets, desenhar na interface, alterar a configuração, escolher os eventos que recebe e conversar com outros plugins.

Eventos de notificação: `start`, `plugins_loaded`, `loaded`, `queue_changed`, `play`, `file_loaded`, `end_file`, `tick`, `property`, `config_changed`, `plugin_loaded`, `plugin_unloaded`, `quit`.

Filtros, que podem alterar ou cancelar uma ação: `resolve_before`, `item_resolved`, `item_before_play`, `mpv_options`, `key`, `command`.

Permissões: o plugin declara o que precisa (como `exec` ou `net`), e você autoriza na primeira vez ou com `plugin allow nome`.

**Atenção:** plugins não são sandbox. Eles têm acesso total ao sistema, então use apenas os que você confia.

## Estrutura do código (Rust)

- `src/main.rs`: opções de linha de comando
- `src/app.rs`: núcleo, fila, comandos e socket de controle
- `src/plugins.rs`: host de plugins
- `src/mpv_ipc.rs`: comunicação com o mpv
- `src/ui.rs`: interface ncurses
- `src/json.rs`, `src/util.rs`, `src/sys.rs`: JSON, utilidades e chamadas de sistema

Os testes de integração rodam sem mpv e yt-dlp reais:

```sh
YTMPV_MPV=tests/fakes/mpv YTMPV_YTDLP=tests/fakes/yt-dlp ./yt-mpv --no-ui lofi
```

## Diferenças em relação à versão C++

- O histórico passou a ser um JSON simples (`~/.yt-mpv/history.json`). A criptografia AES do Python foi removida, porque a chave ficava no código.
- Não usa mais curl, nlohmann/json nem CLI11. Os argumentos e o JSON são implementados no próprio projeto. O `sdk/yt_json.hpp` continua disponível para plugins C++.
- Os plugins são carregados em ordem alfabética, e a interface se ajusta ao redimensionar o terminal.
- Plugins Python da API antiga (`yt_mpv`/curses) precisam ser portados para o protocolo novo.

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE) para detalhes.
