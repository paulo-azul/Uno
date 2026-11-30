# UNO em Hardware (FPGA)

Implementação do jogo de cartas **UNO** (Jogador vs. CPU) em **Verilog HDL**, desenvolvida para a disciplina **ENGC40 - Eletrônica Digital** da **Universidade Federal da Bahia (UFBA)**.

O projeto foi concebido para síntese na placa FPGA **Terasic DE2-115** (Altera/Intel Cyclone IV E - `EP4CE115F29C7`), utilizando apenas os periféricos nativos da placa (botões, chaves, displays de 7 segmentos e LEDs) para representar toda a mecânica e o estado da partida em hardware digital.

---

## Ideia do Projeto

O objetivo foi traduzir as regras do UNO para uma arquitetura digital modular baseada em Máquinas de Estados Finitos (FSMs) e memória embarcada, sem uso de microcontroladores ou software em tempo de execução.

A partida ocorre no formato 1 contra 1 (Jogador humano contra uma CPU autônoma) utilizando o baralho oficial completo de **108 cartas**:

- **76 cartas numéricas**: um `0` e dois pares de `1` a `9` para cada uma das 4 cores.
- **24 cartas de ação coloridas**: 2x Pular (Skip), 2x Inverter (Reverse) e 2x `+2` por cor.
- **8 cartas coringa (pretas)**: 4x Muda de Cor (Wild) e 4x `+4` (Wild Draw Four).

### Regras Implementadas

- **Início da partida**: o baralho é embaralhado em hardware, 7 cartas são distribuídas para cada participante e uma carta numérica é virada como topo inicial da mesa (cartas especiais sorteadas nesse momento são descartadas até sair um número).
- **Validação de jogadas**: uma carta pode ser jogada se combinar a cor com o topo da mesa, se tiver o mesmo valor e categoria, ou se for um coringa.
- **Pular e Inverter**: no formato 1 contra 1, ambas mantêm o turno com o jogador que a utilizou.
- **Empilhamento de penalidades**: cartas `+2` podem ser empilhadas sobre `+2` e `+4` sobre `+4`. Quem não puder (ou não quiser) empilhar compra o total acumulado e perde a vez.
- **Compra normal**: ao comprar uma carta fora de penalidade, se a carta sacada for válida sobre o topo da mesa, ela é jogada automaticamente; caso contrário, é adicionada à mão e o turno passa.
- **Escolha de cor em coringas**: o jogador escolhe a nova cor através das chaves da placa; a CPU seleciona automaticamente a cor da primeira carta colorida em sua mão (ou vermelho caso possua apenas coringas).
- **Reembaralhamento automático**: quando as cartas disponíveis para compra se esgotam, a pilha de descarte acumulada na RAM é reembaralhada automaticamente.
- **Condição de fim de jogo**: vence quem esvaziar a mão primeiro.

---

## Arquitetura do Sistema

![Diagrama de blocos do jogo UNO](diagrama_blocos_uno.jpg)

O sistema é integrado pelo módulo `src/top.v` e dividido nos seguintes blocos:

- **Controlador Principal (`src/controlador.v`)**: FSM central de 23 estados responsável por orquestrar todo o ciclo da partida (preparação, distribuição, alternância de turnos, validação de cartas, efeitos especiais, penalidades acumuladas, escolha de cor, compras/descartes e detecção de vitória ou derrota).
- **Dealer e Memória do Baralho (`src/dealer.v`, `src/card_ram.v`, `src/embaralhar.v`)**:
  - As 108 cartas residem em uma RAM de porta única de 128 x 10 bits (`altsyncram`), inicializada pelo arquivo `src/uno_deck.mif` (gerado por `src/gerar_baralho.py`) e gerenciada como um buffer circular (`head`, `tail`, `count`).
  - O embaralhamento é feito diretamente na RAM via algoritmo **Fisher-Yates**, usando números pseudoaleatórios gerados por um **LFSR de 8 bits** (`embaralhar.v`).
  - A semente do LFSR é obtida de um contador livre de entropia amostrado no instante em que o reset é liberado, garantindo embaralhamentos distintos a cada partida.
- **Módulo do Jogador (`src/player.v`)**: armazena a mão do jogador (até 104 cartas), permite navegação circular pelas cartas, valida a tentativa de jogada com o controlador e compacta o vetor de cartas a cada remoção.
- **Módulo da CPU (`src/cpu.v`)**: armazena a mão da máquina e executa uma varredura sequencial a cada ciclo de clock durante o seu turno, jogando a primeira carta válida encontrada ou comprando caso não exista jogada possível.
- **Controlador Visual (`src/view_controller.v`)**: converte o estado interno do jogo em sinais para os 8 displays de 7 segmentos e os LEDs da placa, integrando:
  - `decorder_cor.v` e `decoder_valor.v`: decodificadores de cor e valor para 7 segmentos.
  - `conversor_bin-dec.v`: conversão binário para decimal das contagens de cartas (com trava visual em `99`).
  - `display_animator.v`: gerencia a exibição da carta do jogador e o modo piscante de seleção de cor para coringas.
  - `led_animator.v`: FSM responsável pelas animações de início de jogo, indicação de turno, alerta de jogada inválida, vitória e derrota.
- **Sincronismo e Temporização (`src/reset_synchronizer.v`, `src/clock_div.v`, `src/timer_2s.v`)**:
  - Sincronizador de reset de 4 estágios contra metaestabilidade.
  - Divisor do clock de 50 MHz para ticks de 12,5 Hz (`tick_animacao`).
  - Temporizador de 2 segundos para dar cadência às jogadas da CPU, alertas e transições visuais.

---

## Codificação das Cartas (10 bits)

Cada carta é representada em um barramento de 10 bits no formato `{categoria[1:0], valor[3:0], cor[3:0]}`:

### Categoria — bits `[9:8]`

| Código | Significado |
| :--- | :--- |
| `00` | Carta numérica (0 a 9) |
| `01` | Carta de ação colorida (Pular, Inverter, +2) |
| `10` | Carta coringa (Muda de cor, +4) |
| `11` | Slot vazio |

### Valor / Ação — bits `[7:4]`

| Hex | Binário | Carta | Exibição no 7-seg |
| :--- | :--- | :--- | :--- |
| `0`–`9` | `0000`–`1001` | Números 0 a 9 | `0`–`9` |
| `A` | `1010` | Pular (Skip) | `A` |
| `B` | `1011` | Inverter (Reverse) | `b` |
| `C` | `1100` | Comprar 2 (+2) | `C` |
| `D` | `1101` | Coringa Muda de Cor | `d` |
| `E` | `1110` | Coringa +4 | `E` |
| `F` | `1111` | Vazio | Apagado |

### Cor — bits `[3:0]` (Codificação One-Hot)

A codificação one-hot permite verificar compatibilidade de cor entre duas cartas com uma única operação lógica `AND` bit a bit.

| Código | Cor | Exibição no 7-seg | Chave de seleção (`SW[4:1]`) |
| :--- | :--- | :--- | :--- |
| `1000` | Vermelho | `d` | `SW[4]` |
| `0100` | Verde | `A` | `SW[3]` |
| `0010` | Azul | `b` | `SW[2]` |
| `0001` | Amarelo | `C` | `SW[1]` |
| `0000` | Preto (Coringa) | `E` | — |

---

## Interface na Placa DE2-115 (Como Jogar)

### Controles (Entradas)

| Periférico | Função |
| :--- | :--- |
| `SW[0]` | Reset do jogo (ativo em alto) |
| `SW[4:1]` | Seletor de cor one-hot ao jogar um coringa (`SW[4]`=Vermelho, `SW[3]`=Verde, `SW[2]`=Azul, `SW[1]`=Amarelo) |
| `KEY[0]` | Avançar para a próxima carta da mão (`Next`) |
| `KEY[1]` | Jogar a carta selecionada / Confirmar cor escolhida no coringa (`Play`) |
| `KEY[2]` | Comprar carta (`Draw`) |

### Displays de 7 Segmentos (Saídas)

| Displays | Informação Exibida |
| :--- | :--- |
| `HEX7` / `HEX6` | Cor e valor da carta selecionada na mão do jogador (durante a escolha de cor do coringa, piscam exibindo `E` em `HEX7` e a cor apontada por `SW[4:1]` em `HEX6`) |
| `HEX5` / `HEX4` | Cor e valor da carta no topo da mesa |
| `HEX3` / `HEX2` | Quantidade de cartas na mão do jogador (dezena e unidade) |
| `HEX1` / `HEX0` | Quantidade de cartas na mão da CPU (dezena e unidade) |

### Feedback nos LEDs

| Evento | Comportamento |
| :--- | :--- |
| Início da partida | `LEDG` e `LEDR` piscam simultaneamente duas vezes quando o embaralhamento termina |
| Turno do jogador | Todos os 9 LEDs verdes (`LEDG[8:0]`) acesos |
| Turno da CPU | Todos os 18 LEDs vermelhos (`LEDR[17:0]`) acesos |
| Jogada inválida | LEDs vermelhos piscam duas vezes e o turno retorna ao jogador |
| Vitória do jogador | Animação de deslocamento (ring counter) nos LEDs verdes por ~5 segundos |
| Vitória da CPU | Animação de deslocamento (ring counter) nos LEDs vermelhos por ~5 segundos |

---

## Estrutura do Repositório

```text
.
├── diagrama_blocos_uno.jpg   # Diagrama de blocos geral do projeto
├── Dealer FSM.drawio         # Diagrama da FSM do dealer
├── src/                      # Projeto principal (Quartus Prime 18.1 + Verilog)
│   ├── Uno.qpf / Uno.qsf     # Projeto e pinagem completa para a DE2-115
│   ├── top.v                 # Módulo de topo
│   ├── controlador.v         # FSM principal das regras do UNO
│   ├── dealer.v              # FSM de embaralhamento, compra e descarte
│   ├── card_ram.v            # RAM do baralho (altsyncram)
│   ├── embaralhar.v          # LFSR parametrizável
│   ├── player.v              # Mão e FSM do jogador humano
│   ├── cpu.v                 # Mão e lógica de jogada da CPU
│   ├── view_controller.v     # Integração de displays e LEDs
│   ├── display_animator.v    # Controle e animação dos displays do jogador
│   ├── led_animator.v        # FSM de animação dos LEDs
│   ├── decorder_cor.v        # Decodificador de cor (one-hot -> 7-seg)
│   ├── decoder_valor.v       # Decodificador de valor/ação (hex -> 7-seg)
│   ├── conversor_bin-dec.v   # Conversor binário para dezena/unidade
│   ├── clock_div.v           # Divisor de clock (50 MHz -> 12,5 Hz)
│   ├── timer_2s.v            # Temporizador de 2 segundos
│   ├── reset_synchronizer.v  # Sincronizador de reset (4 estágios)
│   ├── gerar_baralho.py      # Script Python para gerar o uno_deck.mif
│   ├── uno_deck.mif          # Conteúdo inicial das 108 cartas na RAM
│   ├── tb_uno.v              # Testbench integrado de partida completa
│   └── tbs/                  # Suíte de testbenches por cenário
├── dealer/                   # Desenvolvimento e testes isolados do dealer
├── display/                  # Desenvolvimento e testes isolados do painel visual
└── txt/                      # Anotações de especificação e padronização
```

---

## Como Compilar e Simular

### Síntese na FPGA (Quartus Prime)

1. Abra o projeto `src/Uno.qpf` no **Intel Quartus Prime** (desenvolvido na versão 18.1 Lite Edition).
2. Verifique que o dispositivo selecionado é o `EP4CE115F29C7` (DE2-115) e que a entidade de topo é `top`.
3. Execute a compilação completa (*Start Compilation*) e grave o arquivo `.sof` gerado na placa via *Programmer*.

Caso deseje regenerar o arquivo de inicialização da memória do baralho:

```bash
cd src
python3 gerar_baralho.py
```

### Simulação e Verificação

O projeto conta com um testbench integrado (`src/tb_uno.v`) e uma suíte de testbenches unitários e de cenário em `src/tbs/` (que utilizam `uno_bancada.vh` e um `dealer_controlavel.v` para injetar sequências determinísticas de cartas):

- `tb_distribuicao.v` e `tb_carta_inicial.v`: distribuição inicial e validação da carta da mesa.
- `tb_jogada_player.v` e `tb_compra_player.v`: navegação, jogadas válidas/inválidas e compra do jogador.
- `tb_cpu.v` e `tb_cpu_compra.v`: varredura de mão e compra da CPU.
- `tb_skip.v`, `tb_penalidade.v` e `tb_empilhamento.v`: cartas de ação e acúmulo de `+2` / `+4`.
- `tb_coringa.v` e `tb_coringa_cpu.v`: seleção de cor pelo jogador e pela CPU.
- `tb_win.v` e `tb_lose.v`: condições de fim de jogo.
- `tb_dealer.v` e `tb_view_controller.v`: validação isolada do embaralhador e do painel visual.

Os testbenches podem ser simulados no **ModelSim-Altera** (integrado ao Quartus via NativeLink) ou com simuladores Verilog compatíveis.

---

## Autores

Projeto desenvolvido para a disciplina **ENGC40 - Eletrônica Digital** (UFBA) por:

- [Felipe Trebino](https://github.com/FelipeTrebino)
- [Akim Alvarez](https://github.com/AkimAlvarez)
- [Paulo Azul](https://github.com/paulo-azul)
