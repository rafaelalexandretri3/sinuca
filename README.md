# Sinuca Bola 8

Sinuca para jogar no navegador, na regra Bola 8 ou no par e ímpar de bar:
contra o robô ou online com amigos, cada um no seu computador, em 1 contra 1
ou em duplas. Tudo num
arquivo só, o `index.html`, com cara de mesa de boteco: pano verde, madeira
de imbuia, chão de ladrilho hidráulico e as telas pintadas como placa de bar.

## Como abrir

- **Contra o robô:** dá para abrir o `index.html` direto (dois cliques).
  Funciona sem internet.
- **Online com amigos:** o arquivo precisa estar num endereço da internet
  (por exemplo, GitHub Pages, como o Soma Nove), para o link de convite
  funcionar para os outros.

## Jogar com os amigos

1. Quem vai ser o anfitrião digita o nome e clica em **Criar sala**. A sala
   nasce com o robô na outra cadeira.
2. Manda o **link de convite** (ou o código de 4 letras).
3. O amigo abre o link, digita o nome e clica em **Entrar**: ele toma o
   lugar do robô. Quem entrar depois fica na **plateia** (assiste e manda
   reações).
4. O anfitrião escolhe as **regras** (Bola 8 ou par e ímpar), o **modo**
   (1 contra 1 ou duplas) e a **linha de
   mira** (completa ou curta; vale para a mesa toda, e cada um só vê a linha
   na própria vez) e clica em **Começar**. Na revanche, a saída alterna.

## Duplas

- Quatro cadeiras: Dupla A e Dupla B. Lugar vazio fica com o robô. O
  anfitrião usa **Trocar parceiros** para montar as duplas.
- Quem encaçapa continua batendo até errar. Quando a vez volta para a
  dupla, bate o parceiro: a ordem é A1, B1, A2, B2…
- Contra o robô também dá: escolha "Duplas" na tela inicial e você joga com
  um robô contra dois.

## Plateia

Quem entra com **Só assistir** (ou chega com as cadeiras cheias) ganha um
painel com três brincadeiras, como no Soma Nove:

- **Palpite:** quem encaçapa a próxima bola (1 ponto) e quem vence a partida
  (3 pontos; fecha quando alguém chega na bola final, a 8 ou a 1).
- **Queda de braço:** desafie alguém da plateia ou o Robô Braço-de-Ferro.
  Clique rápido (ou Espaço) para puxar; quem ganha leva 2 pontos.
- **Torcida:** o 📣 aparece ao lado do nome do jogador para todo mundo.

E todo mundo, jogador ou plateia, pode **zoar**: tomate, ovo, torta,
chinelo, rosa e confete voam até o nome de quem você escolher (quem é
atingido leva a mancha na tela inteira), e o **Falar** manda um balão.
O robô às vezes devolve.

Quedas: se o anfitrião cair, o outro jogador assume a sala sozinho e a
partida continua. Se um jogador cair, em 15 segundos o robô joga por ele até
ele voltar (é só abrir o mesmo link ou recarregar a página). Alguém da
plateia também pode clicar em **Entrar no lugar**.

## Controles

- **Mirar:** mexa o mouse. **Shift** ou a **rodinha** fazem o ajuste fino;
  as setas ← → também giram.
- **Bater:** clique na mesa, puxe o mouse para trás e solte. Ou arraste a
  barra de **Força** e solte. No teclado: ↑ ↓ ajustam a força e
  **Espaço** bate (segurar Espaço carrega a força).
- **Efeito:** clique na bola branca da esquerda (em cima = segue, embaixo =
  puxa, dos lados = muda o rebote na tabela). Dois cliques zeram.
- **Celular:** toque e arraste na mesa para mirar e use a barra de força.
  Melhor com o celular deitado.

## Regras (Bola 8)

- Saída com bola na mão atrás da linha. Depois a mesa fica aberta: quem
  encaçapar primeiro fica com o grupo da bola (lisas 1–7 ou listradas 9–15).
- Encaçapou uma sua sem falta, joga de novo.
- Faltas dão bola na mão em qualquer lugar ao adversário: branca cair, não
  acertar nada, acertar primeiro bola do adversário (ou a 8 antes da hora),
  nenhuma bola encostar na tabela depois do contato sem encaçapar.
- A 8 é a última, na caçapa escolhida (o jogo sugere; clique em outra para
  trocar). Perde quem encaçapar a 8 antes da hora, em outra caçapa ou com
  falta. Se a 8 cair na saída, ela volta para a marca.

## Regras (par e ímpar)

Escolha "Par e ímpar" em **Regras** (na tela inicial, contra o robô, ou no
saguão da sala). Segue o regulamento de campeonato de par ou ímpar, com o
que foi combinado para a mesa do jogo:

- As bolas de 2 a 15 vão no triângulo, cheio e sem a ponta, e se dividem em
  **pares** e **ímpares**. A **1** amarela é o ás: fica encostada na tabela
  do lado oposto ao triângulo e é a última a cair.
- A branca sai sempre do ponto do meio da linha; não há bola na mão. A
  primeira bola que cair, já na saída, define o grupo. Vale mesmo se a
  branca cair junto ("matou e se suicidou"): a bola é de quem matou, a vez
  passa e sai a menor do adversário. Se caírem uma par e uma ímpar, vale a
  primeira, e a vez passa sem penalidade.
- Encaçapou uma sua sem falta, joga de novo. Bola do adversário que cair
  conta para ele.
- **Falta** (branca cair, não acertar nada, acertar primeiro bola do
  adversário ou a 1 antes da hora): sai da mesa a **menor bola do
  adversário** e a vez passa. A branca fica onde parou; se caiu, volta para
  o ponto do meio.
- Terminadas as suas, mate a 1 em **qualquer caçapa** e vença. Perde quem
  deixar a 1 cair antes da hora. Se ela cair com falta no fim e o adversário
  ainda tiver 2 bolas ou mais, ela volta, sai a menor dele e a vez passa; com
  uma ou nenhuma, perde. Na saída, a 1 só volta para o lugar.
- Se o adversário já terminou as dele e só falta a 1, qualquer falta sua
  (inclusive a branca cair) tira a 1 da mesa e ele vence.

## Como funciona por dentro

- A física roda em passos fixos de 1 ms, só com contas que dão o mesmo
  resultado em qualquer navegador. Online, só a tacada (direção, força,
  efeito) viaja pela rede; cada computador anima a mesma jogada, e o
  anfitrião manda as posições finais como referência.
- As bolas deslizam e depois rolam (por isso o efeito em cima/embaixo
  funciona de verdade), o efeito lateral muda o rebote nas tabelas e as
  bolas podem parar na boca da caçapa. As pontas das tabelas nas bocas são
  arredondadas, como o couro de verdade: no desenho e na batida.
- O robô testa as jogadas no próprio simulador antes de bater. No Difícil
  ele também pensa onde a branca vai parar; o erro de mira diminui com a
  dificuldade.
- O estalo entre as bolas e a tacada são gravações reais de sinuca,
  recortadas e guardadas dentro do próprio arquivo. A força da batida muda o
  volume e deixa o som um pouco mais abafado quando a batida é fraca, como na
  mesa de verdade. A batida na tabela, a bola caindo na caçapa e a bola
  correndo na canaleta até a gaveta também são gravações. A batida na tabela
  sai abafada e macia, como bola em borracha forrada de pano, e não estalada
  como em madeira. O som vem do lado da mesa onde aconteceu, e o rolar das
  bolas acompanha a velocidade.
- A música de fundo é "Crowded Pub", uma música animada de bar, gravada e
  guardada dentro do próprio arquivo; ela repete sem emenda. O botão
  **🎵 Música** liga e desliga. O botão **Som** abre o volume: um controle
  para os efeitos, outro para a música e um botão para silenciar tudo. O
  navegador lembra a escolha.
- A biblioteca de conexão (PeerJS 1.5.5, licença MIT) está embutida no
  arquivo, igual ao Soma Nove; as salas passam pelo servidor público
  0.peerjs.com.

## Créditos dos sons

Gravações do [Freesound](https://freesound.org), todas com licença CC0
(domínio público), recortadas para o jogo:

- "billiard ball clack", de Za-Games
- "Pool balls.wav", de bsumusictech
- "pool_break.wav", de reg7783
- "SPRTIndor_Billiards Cue Strike x 3", de harrisonlace
- "BILLIARD pool shots- CsG.wav", de csaszi
- "pool-ball-bounce-off-rail.wav", de mccarthy
- "B_1 pool ball falling.wav", de Yarmonics
- "Pool Ball Sinking", de ChloePieterse
- "Inside_Pool_Table.WAV", de AmberdeMeillon

Música do [OpenGameArt](https://opengameart.org), também CC0:

- "Crowded Pub" (versão 2025), de Bobjt

## Limites conhecidos

- Se a aba ficar escondida durante uma tacada, a animação pula direto para o
  resultado (o navegador não desenha abas escondidas).
- No celular em pé a mesa fica pequena.
