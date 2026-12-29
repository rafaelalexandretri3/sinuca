# Sinuca Bola 8

Sinuca (regra Bola 8) para jogar no navegador: contra o robô ou online com
amigos, cada um no seu computador. Tudo num arquivo só, o `index.html`.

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
4. O anfitrião escolhe a linha de mira (completa ou curta) e clica em
   **Começar**. Na revanche, a saída alterna.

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

## Como funciona por dentro

- A física roda em passos fixos de 1 ms, só com contas que dão o mesmo
  resultado em qualquer navegador. Online, só a tacada (direção, força,
  efeito) viaja pela rede; cada computador anima a mesma jogada, e o
  anfitrião manda as posições finais como referência.
- As bolas deslizam e depois rolam (por isso o efeito em cima/embaixo
  funciona de verdade), o efeito lateral muda o rebote nas tabelas e as
  bolas podem parar na boca da caçapa.
- O robô testa as jogadas no próprio simulador antes de bater. No Difícil
  ele também pensa onde a branca vai parar; o erro de mira diminui com a
  dificuldade.
- A biblioteca de conexão (PeerJS 1.5.5, licença MIT) está embutida no
  arquivo, igual ao Soma Nove; as salas passam pelo servidor público
  0.peerjs.com.

## Limites conhecidos

- Se a aba ficar escondida durante uma tacada, a animação pula direto para o
  resultado (o navegador não desenha abas escondidas).
- No celular em pé a mesa fica pequena.
