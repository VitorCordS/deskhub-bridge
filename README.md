# DeskHub Bridge — Extensão Oficial Firefox (`v3.0.1`)

Extensão unificada oficial do ecossistema **DeskHub Smart Display** para Firefox (compatível com **Mozilla Add-ons / AMO**, `strict_min_version: 142.0`, `data_collection_permissions: none`).

## Recursos Principais
- **Auto-detecção de hardware via `GET /ping`:** identifica automaticamente **DeskHub Mini (1.8" 160×128)**, **DeskHub Pro Touch (2.4" 320×240 + SD)** ou **DeskHub Circle (1.28" 240×240 Redondo)**.
- **Preview físico dinâmico ao vivo:** a moldura do popup se transforma fisicamente entre retangular compacta, widescreen touch e vidro redondo estilo smartwatch.
- **YouTube Music + Spotify Web:** captura faixa, artista, progresso em tempo real, capa convertida para **RGB565** (`82×82` no Mini / `100×100 HD` no Pro Touch e Circle) e **letras sincronizadas via LRCLIB**.
- **Controles rápidos:** troca de telas (`Auto`, `Trocar`, `PC`, `Pomodoro`, `Relógio`), barra exclusiva Pro Touch (`Galeria SD`, `Menu Touch`, `Calibrar`), ações do gato na tela de descanso e atalho direto para o painel **Wi-Fi (`/wifi`)** do ESP8266.

## Como testar localmente no Firefox
1. Abra `about:debugging#/runtime/this-firefox`
2. Clique em **Carregar extensão temporária...**
3. Selecione o arquivo `manifest.json` na raiz deste repositório.

## Licença
MIT
