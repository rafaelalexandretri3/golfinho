# Golfinho — minigolfe com os amigos

Minigolfe 3D no navegador para jogar com os amigos: todos jogam o **mesmo buraco ao mesmo tempo**, cada um com a sua bola, e as bolas podem bater umas nas outras. O mapa é a **Ilha do Golfinho**, com 18 buracos (par 52).

É um arquivo só (`index.html`), sem servidor próprio: a conexão entre os jogadores é direta (WebRTC, via PeerJS), e quem cria a sala é o anfitrião. Se o anfitrião cair no meio da partida, outro jogador assume sozinho.

## Como jogar

- **Tacada:** segure o botão esquerdo do mouse e puxe para trás. Quanto mais puxar, mais forte; solte para tacar. Também dá para segurar `Espaço` e soltar na hora certa.
- **Mira:** a tacada vai para onde a câmera olha. Gire com o botão direito arrastando ou com `A`/`D` (setas também). `W`/`S` sobem e descem a câmera, e a rodinha aproxima.
- `Esc` cancela a tacada · `R` volta a bola para onde estava (+1 tacada) · `Tab` mostra o placar · `1` a `6` mandam recados · `Q`/`E` trocam quem você assiste depois de acertar.
- No celular, um dedo gira a câmera e o botão redondo dá a tacada (segure e puxe).

## Regras

- Limite de 10 tacadas por buraco. Quem não acerta fica com as tacadas que tinha + 2 (no máximo 12).
- Cada buraco tem 2 min 30 s; depois que alguém acerta, quem falta tem no máximo mais 1 minuto.
- Água ou fora da pista: a bola volta para onde estava e soma 1 tacada.
- Quem tiver menos tacadas no total ganha.

## Moedas, chapéus e conquistas

- Cada buraco esconde 2 moedas. Hole-in-one dá 3 moedas, eagle 2 e birdie 1. Terminar a partida dá 3, e vencer (com pelo menos mais alguém) dá mais 3.
- No **Armário** ficam 18 chapéus, 14 bolas e 6 rastros (alguns já vêm de graça; o resto se compra com moedas). Mais 7 itens só saem com conquistas (coroa, auréola, bola dourada, bola arco-íris, rastro arco-íris…).
- Tudo fica salvo no navegador (`localStorage`).

## Sala

- **Jogar com robôs:** de 0 a 3 robôs, fáceis, médios ou bons; dá para jogar os 18 buracos, só a ida (1 a 9) ou só a volta (10 a 18).
- **Criar sala:** gera um código de 4 letras e um link para mandar. Até 8 jogadores, robôs incluídos. O anfitrião escolhe se as bolas batem umas nas outras.
- **Entrar só para assistir:** quem entra com a partida em andamento fica na plateia e pode assumir o lugar de um robô (ou de quem caiu).

## Como está montado

Este repositório tem só o jogo pronto: o `index.html` traz tudo dentro (código, estilos, three.js e PeerJS). Para rodar no próprio computador:

```
python -m http.server 8000 --bind 127.0.0.1
```

e abra `http://127.0.0.1:8000/`.

Por dentro: a física é própria (a bola é uma esfera contra uma malha de triângulos, simulada 240 vezes por segundo), o anfitrião simula a partida inteira e manda as posições para os outros cerca de 15 vezes por segundo, e os robôs escolhem a tacada simulando dezenas de tentativas antes de bater.

## Créditos

- [three.js](https://threejs.org/) r170 — licença MIT (o aviso vai junto, dentro do `index.html`).
- [PeerJS](https://peerjs.com/) 1.5.5 — licença MIT; usa o servidor público gratuito da PeerJS só para os jogadores se acharem.
- Sons e música gerados no próprio jogo (Web Audio), sem arquivos de áudio.
- Pista, modelos e visual originais.
