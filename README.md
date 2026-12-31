# Golfinho — minigolfe com os amigos

Minigolfe 3D no navegador para jogar com os amigos: todos jogam o **mesmo buraco ao mesmo tempo**, cada um com a sua bola, e as bolas podem bater umas nas outras. São três mapas, cada um com 15 buracos (par 45), escolhidos por cartões com foto na tela inicial:

- **Praia do Golfinho** (o principal): pistas numa ilha de areia cercada de mar, com coqueiros, guarda-sóis, píer, farol, barquinhos e golfinhos pulando. Quem cai na água ou na areia volta para onde estava.
- **Órbita do Golfinho**: pistas que flutuam no espaço, entre asteroides, planetas e estações, com anéis que dão a mochila a jato. Quem cai da pista se perde no espaço.
- **Casarão do Golfinho**: uma trilha numa noite de Halloween que começa no quintal de uma casa viva, de olhos que piscam e porta com dentes: portão, cemitério com lápides que sobem e descem, riacho com uma ponte quebrada e a varanda, que sobe em curva até a boca da casa. Lá dentro, cada buraco é um cômodo fechado e a pista é feita do que tem nele: as mesas redondas e a ponte de pratos da sala de jantar, a bancada e o fogão da cozinha, a pista de dança do salão de baile, a cornija da lareira, a escadaria em caracol que sobe, a banheira do banheiro, os tapetes voadores do sótão, a escada e os corredores do porão. Tem portas que engolem a bola e a cospem por um alçapão, bocas de fogo que sopram a bola para cima, uma mandíbula que abre e fecha, fantasmas que dançam e um chão que pulsa com o coração. Todo buraco tem um atalho para hole-in-one, que pede tabela, ângulo ou tempo certo. No fim do buraco 15, a bola acerta o coração da casa e ela desmorona.

É um arquivo só (`index.html`), sem servidor próprio: a conexão entre os jogadores é direta (WebRTC, via PeerJS), e quem cria a sala é o anfitrião. Se o anfitrião cair no meio da partida, outro jogador assume sozinho.

## Como jogar

- **Tacada:** segure o botão esquerdo do mouse e puxe para trás. Quanto mais puxar, mais forte; solte para tacar. Também dá para segurar `Espaço` e soltar na hora certa. A barra tem 4 partes e a força é proporcional (metade da barra, metade da distância); a marquinha rosa mostra a força da tacada anterior. No menu, **Mouse** ajusta o quanto precisa puxar.
- **Com a bola andando:** clique ou `Espaço` pula (se a sala deixar) e `F` segurado é o freio de mão. O botão esquerdo não gira a câmera.
- **Mochila a jato (só na Órbita):** passe por dentro de um anel azul (buracos 1, 3, 5, 7 e 15) para ganhar a mochila. Com a bola andando, segure `Espaço` ou o botão do mouse para subir. O combustível dura uns 5 segundos e só empurra para cima: dá para pular paredes, salvar uma bola que caiu da pista ou tentar atalhos.
- **Mira:** a tacada vai para onde a câmera olha. Gire só com o botão direito arrastando ou com `A`/`D` (setas também). `W`/`S` sobem e descem a câmera, e a rodinha aproxima. Parede ou enfeite entre a câmera e a bola fica transparente.
- `Esc` cancela a tacada · `R` volta a bola para onde estava (+1 tacada) · `Tab` mostra o placar · `1` a `6` mandam recados · `Q`/`E` trocam quem você assiste depois de acertar.
- No celular, um dedo gira a câmera e o botão redondo dá a tacada (segure e puxe).

## Regras

- Limite de 12 tacadas por buraco. Quem não acerta fica com as tacadas que tinha + 2 (no máximo 14).
- Cada buraco tem 2 minutos (se acabar, + 2 tacadas); depois que alguém acerta, quem falta tem no máximo mais 1 minuto.
- Água ou fora da pista (o mar e a areia da Praia, um buraco negro ou o vazio da Órbita, o riacho, o mato, o assoalho podre ou o escuro do Casarão): a bola volta para onde estava e soma 1 tacada.
- A bola cai no buraco como num buraco de verdade: pelo centro entra até bem rápida, de raspão só devagar; um pouco rápida demais, ela pega na borda e desvia.
- Quem tiver menos tacadas no total ganha. O placar (`Tab`) e a lista do lado mostram 1º, 2º, 3º… e trocam de ordem conforme as tacadas. O placar e o painel do jogo mudam de visual com o mapa (praia, espaço ou Halloween).

## Moedas, chapéus e conquistas

- Cada buraco esconde 2 moedas. Hole-in-one dá 3 moedas, eagle 2 e birdie 1. Terminar a partida dá 3, e vencer (com pelo menos mais alguém) dá mais 3.
- No **Armário** ficam 32 chapéus, 27 bolas e 15 rastros (alguns já vêm de graça; o resto se compra com moedas), entre eles os de Halloween: abóbora iluminada, chapéu de bruxa, lençol de fantasma, asas de morcego, vela derretida, bola de olho, de abóbora, de teia e de gosma, e rastros de morcegos, fantasma e folhas secas. Clicar num item que você não tem coloca ele na bola para provar; depois é só comprar ou voltar ao seu visual. Mais 7 itens só saem com conquistas (coroa, auréola, bola dourada, bola arco-íris, rastro arco-íris…).
- Tudo fica salvo no navegador (`localStorage`).

## Sala

- **Mapa:** escolha na tela inicial; na sala, o anfitrião escolhe.
- **Jogar com robôs:** de 0 a 3 robôs, fáceis, médios ou bons; dá para jogar os 15 buracos, só a ida (1 a 8) ou só a volta (9 a 15).
- **Criar sala:** gera um código de 4 letras e um link para mandar. Até 8 jogadores, robôs incluídos. O anfitrião escolhe se as bolas batem umas nas outras, o pulo (desligado, 1 por tacada ou à vontade) e o freio de mão.
- **Entrar só para assistir:** quem entra com a partida em andamento fica na plateia e pode assumir o lugar de um robô (ou de quem caiu).

## Créditos

- [three.js](https://threejs.org/) r170 — licença MIT (`src/vendor/THREE_LICENSE.txt`).
- [PeerJS](https://peerjs.com/) 1.5.5 — licença MIT; usa o servidor público gratuito da PeerJS só para os jogadores se acharem.
- Batidas, tacada, buraco, água e para-choque: gravações CC0 (domínio público) do [Freesound](https://freesound.org/) — "putt.wav" (170129), "Golf Ball Putt.wav" (lmbubec), "Golf ball in hole.wav" (Scottrex05), "Minigolf putt, right into the hole!" (pfranzen), "golf ball hits.wav" (fluctuating_frequency), "ball_wall.wav" (mmmtoop), "Golf Ball Dropping" (hestrain), "Splash" (swordofkings128) e "boing.wav" (BranRainey). Recortadas e guardadas dentro do `index.html`.
- Música e os demais efeitos gerados no próprio jogo (Web Audio).
- Pista, modelos e visual originais.
