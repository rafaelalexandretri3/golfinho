# Golfinho — minigolfe com os amigos

Minigolfe 3D no navegador para jogar com os amigos: todos jogam o **mesmo buraco ao mesmo tempo**, cada um com a sua bola, e as bolas podem bater umas nas outras. O mapa é a **Ilha do Golfinho**, com 15 buracos (par 45).

É um arquivo só (`index.html`), sem servidor próprio: a conexão entre os jogadores é direta (WebRTC, via PeerJS), e quem cria a sala é o anfitrião. Se o anfitrião cair no meio da partida, outro jogador assume sozinho.

## Como jogar

- **Tacada:** segure o botão esquerdo do mouse e puxe para trás. Quanto mais puxar, mais forte; solte para tacar. Também dá para segurar `Espaço` e soltar na hora certa. A barra tem 4 partes e a força é proporcional (metade da barra, metade da distância); o anel no chão mostra até onde a bola iria numa pista reta. No menu, **Mouse** ajusta o quanto precisa puxar.
- **Com a bola andando:** clique ou `Espaço` pula (se a sala deixar) e `F` segurado é o freio de mão.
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

- **Jogar com robôs:** de 0 a 3 robôs, fáceis, médios ou bons; dá para jogar os 15 buracos, só a ida (1 a 8) ou só a volta (9 a 15).
- **Criar sala:** gera um código de 4 letras e um link para mandar. Até 8 jogadores, robôs incluídos. O anfitrião escolhe se as bolas batem umas nas outras, o pulo (desligado, 1 por tacada ou à vontade) e o freio de mão.
- **Entrar só para assistir:** quem entra com a partida em andamento fica na plateia e pode assumir o lugar de um robô (ou de quem caiu).

## Créditos

- [three.js](https://threejs.org/) r170 — licença MIT (`src/vendor/THREE_LICENSE.txt`).
- [PeerJS](https://peerjs.com/) 1.5.5 — licença MIT; usa o servidor público gratuito da PeerJS só para os jogadores se acharem.
- Batidas, tacada, buraco, água e para-choque: gravações CC0 (domínio público) do [Freesound](https://freesound.org/) — "putt.wav" (170129), "Golf Ball Putt.wav" (lmbubec), "Golf ball in hole.wav" (Scottrex05), "Minigolf putt, right into the hole!" (pfranzen), "golf ball hits.wav" (fluctuating_frequency), "ball_wall.wav" (mmmtoop), "Golf Ball Dropping" (hestrain), "Splash" (swordofkings128) e "boing.wav" (BranRainey). Recortadas e guardadas dentro do `index.html`.
- Música e os demais efeitos gerados no próprio jogo (Web Audio).
- Pista, modelos e visual originais.
