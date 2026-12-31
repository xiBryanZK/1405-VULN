# exlpo 14.05 — PS4 WebKit exploit host (USER)

Host estático para **PS4 14.05** (14.050.001), com os arquivos da versão **USER**
do exploit (página única + payload + worker). Feito para ser hospedado em
**GitHub Pages** ou em qualquer servidor HTTP estático.

> **Crédito principal:** o exploit original de userland e kernel é do
> **mansoor0x**. Este repositório é apenas um fork com correções de falhas,
> otimizações e uma versão de hospedagem mais limpa. Todo o crédito pela
> técnica original (WebKit CSSFontFace UAF, race DCE, fake socket/estruturas,
> kernel R/W, root e cadeia de payload) é dele.

## Créditos

- **mansoor0x** — exploit original **`exlpo`** (userland + kernel):
  WebKit CSSFontFace UAF, race no DCE, fake socket/fake file, kernel R/W,
  root e execução do payload.
  - Upstream: https://github.com/mansoor0x/exlpo
  - X: [@ZeroMan_1](https://x.com/ZeroMan_1)
- **SiSTRo** — **GoldHEN** (`goldhen.bin` 2.4b19.3).
- **xiBryan** — fork, correções de estabilidade/velocidade e empacotamento
  desta versão USER para hospedagem.

Este repositório **não reivindica autoria do exploit original**; nós apenas
corrigimos falhas e otimizamos o que o mansoor0x já havia feito.

## Correções e melhorias do fork (xiBryan)

- **LOGSOCK sem travar**: `connect()` agora vai para `127.0.0.1:1` (loopback,
  falha imediata com ECONNREFUSED) em vez do IP fixo antigo que podia ficar
  minutos esperando TCP timeout.
- **Fix do panic do race DCE (`sigprocmask`)**: bloqueio de sinais com
  `sigprocmask` (syscall 340, `SIG_SETMASK`, máscara 16×`0xff`) antes dos
  ioctls do DCE nos park workers, main e rigs. Evita o caminho de erro do
  `sub_51C760` quando um sinal (`EINTR`/`ERESTART`) interrompe o `msleep`, que
  fazia NULL deref em `0x50ECE9` e desligava o console.
- **FIX0 (P14)**: ROP no kernel (`buildFire`) zera `fd_ofiles[1]` e `[2]` logo
  após localizar `procAddr` no STAGE14, antes dos scans e FIREs seguintes.
- **MOVFD (fix do panic aleatório no STAGE14)**: depois de vencer o race, o
  fake file é movido do `fd3` para um fd livre com
  `dup(3)` + `close(3)` + `dup(logFd)`, e um socket válido volta para o `fd3`.
  O `dup2` é negado pela política do PS4 para o nosso crédito (EPERM), mas o
  `dup` é permitido. O STAGE14 inteiro usa o `qFd` (normalmente `0x81`).
  Isso elimina os panics quando threads de fundo do WebKit usavam o fd3
  enquanto ele ainda era o fake file.
- **Sem beacons/logs pesados no USER**: nenhuma requisição `sendBeacon`,
  nenhum `results.log`, nenhuma telemetria. A interface mostra só etapas,
  estado, timer e o stopcard.
- **Velocidade (P0–P12)**:
  - `scanOne` com `indexOf` nativo;
  - preload assíncrono do `goldhen.bin`;
  - park workers começam a subir logo após o STAGE5;
  - scans em lote (40 páginas por chamada, 1 `write`/`recv` por lote);
  - escritas low-memory em lote via ROP;
  - spray de sockets em lote;
  - HIMAP em lotes de 8 mmaps;
  - `wireAll` no `rpc_worker.js` (menos RPCs por worker);
  - limite de 35 parkRigs;
  - enumeração de memória até `0x212000000`.
- **UI limpa para TV/PS4**: layout enxuto, passos do chain, estado grande,
  timer, stopcard com mensagens em inglês e botão START.
- **Sem cache offline/AppCache**: removido para evitar build antigo em cache
  e cópia persistente no console.

## Arquivos

| Arquivo | Descrição | Tamanho | MD5 |
|---|---|---:|---|
| `index.html` | página do exploit (USER) | 160.591 B | `a61f0ef8ff45892d22dc0a1ea08bc537` |
| `rpc_worker.js` | worker com `wireAll` | 5.636 B | `988b64e2c6d7a0c17e320a6c8ebb2a31` |
| `goldhen.bin` | GoldHEN 2.4b19.3 | 326.808 B | `b07dd4ad3bee3da35b1a54be933ee8fd` |
| `f.ttf` | fonte malformada do UAF | 32.768 B | `652a4dad351ad8b991ac8a342bbf60a4` |

`index.html`: **160.591 B**, MD5 `a61f0ef8ff45892d22dc0a1ea08bc537`.

## Como usar

1. Hospede os 4 arquivos na raiz de um site estático (ex.: GitHub Pages).
   A página usa apenas caminhos relativos (`rpc_worker.js`, `goldhen.bin`,
   `f.ttf`).
2. No navegador do PS4, abra a URL (recomendado **boot limpo**, sem GoldHEN
   carregado) e clique em **START**.
3. Ao vencer o race, o exploit carrega o `goldhen.bin` automaticamente
   (portas 9090/3232/2121).
4. Se aparecer **`RACE LOST — TRY AGAIN`**, limpe cookies/dados do navegador
   (menu do navegador → Settings → Delete cookies and data), reabra e tente de
   novo — várias tentativas no mesmo boot podem ser necessárias. Se o console
   travar/desligar, reinicie o PS4 antes de tentar novamente.

Observação: GitHub Pages serve em HTTPS; confirme se o browser do PS4 14.05
aceita o certificado/HTTPS. Se não aceitar, use um host HTTP simples.

## Aviso

Projeto de estudo/pesquisa para a comunidade PS4. Todos os créditos da técnica
original são de **mansoor0x**; GoldHEN é de **SiSTRo**. Não use para fins
ilegais ou para acessar serviços online da PSN.
