# SD Saint Seiya Paradise (PT-BR v2.0)

Patch de revisão e correção em Português Brasileiro para **Saint Paradise - Saikyou no Senshi-tachi** (Game Boy), baseado na tradução **v1.3a** feita por **L_Victor** (*Evil Darkness*).

> Este repositório contém **apenas o patch `.ips`** e documentação. Nenhuma ROM protegida por direitos autorais é distribuída aqui.

## O que há de novo na v2.0

- **Diálogo das cavernas do Monte Fuji corrigido e fiel ao japonês:** adicionada a indicação de fala **`Shun:`** que faltava antes de ele responder ao irmão (antes parecia que o próprio Ikki falava consigo mesmo), substituído o erro *"Irmãozinho!"* por **`Irmão!`**, restauradas as falas completas de Ikki, Seiya e Pégaso Negro, corrigida a cena pós-luta e completado o texto do capacete da **`Armadura Dourada`**.
- **Correções de personagens, dicas e NPCs trocados:** corrigidos ponteiros quebrados em que **Jisty** falava como **Koji**, em que **Misty** falava como **Spartan**, corrigido o erro em que **Tatsumi** dizia *"Só vamos devolvê-la"* no rapto de Saori, restaurada a dica da **árvore isolada** para a carta *Tremor* e a dica da sala depois de Leão dada por **Aiolia** para a carta *Raio*, além das falas originais de NPCs da cidade, Mansão Kido e **Okki** na Vila Tecno.
- **Revisão geral de português e encaixe nas caixas:** ajustados espaçamentos, próclises em início de frase, quebras de caixa em 4 linhas nos diálogos das Doze Casas e de Poseidon, e pequenos desvios de tradução (*Como está Poseidon?* no lugar de *Cadê Poseidon?*, *Gêmeos!* sem espaço antes da exclamação).
- **Descrições de cartas do Capítulo 3 corrigidas:** corrigidas 3 descrições trocadas na interface de cartas para refletirem o original japonês e a função real no jogo: as **7 Armas de Libra** (*Esquiva Kanon* → **`Quebra Pilar`**), **`Sinfon.`** (*Paral.Poseidon* → **`Impede Kanon`**) e **`Excal.`** do Cap. 3 (*Chama Ikki* → **`Passa as lanças`**).
- **Nomes de inimigos genéricos fiéis ao japonês:** corrigidos termos antigos da `v1.3a` (*C.Perdido* para **`C. Errante`** e **`M. Errante`**, *Matador* para **`Assassino`**, *Mágico* para **`Servo`** e **`Sacerdote`**, *Lutador* para **`Capitão`**, *Oficial* para **`Soldada`**, e *Parente* para **`Escolta`**).
- **Correção de mapa nas 5 salas de 9 baús e no Santuário:** corrigido o bloco fora do lugar no chão das salas de tesouro de 9 baús (erro que vinha desde a versão japonesa original) e corrigidos dois blocos trocados da `v1.3a` no Santuário.
- **Tela título:** mantida a arte do logotipo **`SAiNT SEiYA PARADiSE`**, aplicada a fonte grossa original de 1992 da Bandai em toda a tela inicial com **`INÍCIO CONTINUAR`** em caixa alta, restaurados os créditos oficiais originais (**`© MASAMI KURUMADA`**, **`© SYUEISYA`**, **`© TOEI ANIMATION`**, **`© BANDAI 1992`**) e exibido **`PT-BR PATCH 2.0`** no rodapé (mantendo os créditos de **L_Victor** / *Evil Darkness* neste guia e nos manuais).

## O que foi corrigido na v1.4

- **Correção de erros gráficos e de tabelas:** corrigidos dados fora de texto que quebravam gráficos dos personagens na vila de testes (NPCs virando blocos/portas `16x16`) e outras tabelas internas.
- **Remoção de trechos restantes em espanhol:** traduzidos diálogos que ainda estavam em espanhol (bloco de Kanon / Dragão Marinho, Escudo do Santuário, Chefe Ogata, falas de batalha e mensagens de itens).
- **Pontuação e acentuação:** removidos sinais `¡` que sobraram, corrigido caractere inválido em *Indico*, garantida a acentuação correta na tabela da fonte (`â`, `ô`, `õ`, `º`) e atualizada a ortografia (*Seiya*, *ideia*, *voo*, *Fênix*, *guardiões*, *demônio*, *Bem-vindos*, entre outros).
- **Naturalidade e fidelidade ao japonês:** corrigidos falsos cognatos, tratamento (*você*), tempos verbais, falantes (*Shura*, *Shiryu*), desvios de enredo da v1.3a (*carta Shunrei* no Yomotsu em vez de *Tonfa*, remoção de dica falsa em Gêmeos, *BigBang*, *Ainda é meu amigo*, falas da Vila Tecno de *Wad* e *Chefe Ogata*, preservação do diálogo original de *Ooishi*, *Estarei olhando por vocês*) e concordância (*Agil.*/*Agilidade*, *tá corado!*, *de dano*, *minha Excalibur*, etc.).
- **Nomes oficiais (CavZodiaco / Série Clássica BR):** padronização de personagens, golpes e cartas (*Aiolia*, *Aiolos*, *Milo*, *Mu*, *Camus*, *Bian*, *Io*, *Sorento*, *Isaak*, *Dócrates*, *Shô*, *Cássios*, *Minu*, *Jisty*, *Sírius*, *Thetis*, *Jaki*, *Moses*, *Algethi*, *Capella*, *Algol*, *Krishna*, *Tremy*, *Guerra Galáctica*, *Jamiel*, *Tóquio*, *Meteoro de Pégaso*, *Cólera do Dragão*, *Triâng.Dourado*, *Poder Héracles*, *Corrente Nebulosa*, *Trovão Aurora*, *Relâmpago de Plasma*, *Tesouro do Céu*, *Onda Relâmpago*, etc.) com ajuste seguro das tabelas.
- **Tela título:** logo corrigido de **`SAINT SEYA`** para **`SAINT SEiYA`** (seguindo o estilo da fonte de `SAiNT` e `PARADiSE`) e indicação atualizada na época para **`PATCH 1.4`**, mantendo os créditos originais da *Evil Darkness / L_Victor*.

Veja a lista completa de mudanças em [CHANGELOG.md](CHANGELOG.md).

## ROM base necessária

Aplique o patch **diretamente sobre a ROM japonesa limpa** (não aplique por cima da `v1.3a` nem da `v1.4`):

| Campo | Valor |
| :--- | :--- |
| **Jogo (No-Intro)** | `Saint Paradise - Saikyou no Senshi-tachi (Japan).gb` |
| **Tamanho** | `262.144` bytes |
| **CRC32** | `D6FE3C56` |
| **SHA-1** | `E7CF9EABEAD0E5C0D3228871BB8219643E5BD7E0` |

## Como aplicar o patch

1. Baixe o arquivo `SD Saint Seiya Paradise (PT-BR v2.0).ips` na pasta [`patch/`](patch/) ou na aba **Releases**.
2. Use um aplicador de IPS como **Floating IPS (Flips)**, **Lunar IPS** ou o aplicador web **RomPatcher.js**.
3. Selecione a ROM japonesa limpa acima e o arquivo `.ips` para gerar a ROM traduzida.

## Guias e Documentação

- **[Manual do Jogador](MANUAL.md):** Controles, menus, atributos dos personagens, evolução das armaduras, técnicas, cartas, lojas, glossário e bastidores *(sem spoilers)*.
- **[Detonado](DETONADO.md)** *(com spoilers)*: Passo a passo dos Capítulos 1 a 3, uso das cartas-chave obrigatórias e segredo da Vila Tecno.
- **[Bestiário dos Chefes](BESTIARIO.md)** *(com spoilers)*: Nível, HP, CP, Ataque, Defesa, Agilidade e EXP de todos os chefes e subchefes.

## Créditos

- **Tradução original (v1.3a):** L_Victor (*Evil Darkness*)
- **Revisão, correções, v1.4 e v2.0:** chocoelho
