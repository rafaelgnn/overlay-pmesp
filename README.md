# Overlay PMESP — Início de Live para OBS

Tela animada de início / pausa de live, em 1920×1080, criada a partir da overlay da Polícia Militar do Estado de São Paulo.

## O que tem

- Fundo com a arte original da PMESP, com zoom lento
- Luzes de sirene vermelha e azul piscando e holofote do helicóptero
- Letreiro “A LIVE VAI COMEÇAR” e selo “Começando em breve”
- Contagem regressiva (padrão 5 min, com atalhos de 3, 5, 10 e 15 min) — ao zerar, mostra “Estamos ao vivo!”
- Modos Início, Pausa e Encerramento, textos editáveis
- Modo OBS, que esconde os controles e deixa só a tela cheia

## Arquivos

- `index.html` — a tela completa, em um único arquivo (a imagem de fundo já está embutida nele). É só abrir no navegador ou usar no OBS.

## Como usar no OBS

### Opção 1 — arquivo local
1. Baixe o `index.html` deste repositório.
2. No OBS, adicione uma fonte **Browser Source**.
3. Marque **Local file** e selecione o `index.html`.
4. Coloque largura **1920** e altura **1080**.

### Opção 2 — pelo GitHub Pages
1. No GitHub, vá em **Settings > Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**.
3. Salve e aguarde o link, que será algo como `https://rafaelgnn.github.io/overlay-pmesp/`
4. No OBS, adicione uma fonte **Browser Source** com essa URL, largura **1920** e altura **1080**.

No Modo OBS da própria página, os controles somem e fica só a tela da live.
