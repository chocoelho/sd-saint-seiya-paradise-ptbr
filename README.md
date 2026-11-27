# SD Saint Seiya Paradise (PT-BR v1.4)

Patch de revisão e correção em Português Brasileiro para **Saint Paradise - Saikyou no Senshi-tachi** (Game Boy), baseado na tradução **v1.3a** feita por **L_Victor** (*Evil Darkness*).

> Este repositório contém **apenas o patch `.ips`** e documentação. Nenhuma ROM protegida por direitos autorais é distribuída aqui.

## O que foi corrigido na v1.4

- **Correção de bugs gráficos e de tabelas:** revertidos bytes fora de texto que quebravam sprites na vila de testes (NPCs virando blocos/portas `16x16`) e outras tabelas internas.
- **Remoção de trechos restantes em espanhol:** traduzidos diálogos que ainda estavam em espanhol (bloco de Kanon / Dragão Marinho, Escudo do Santuário, Chefe Ogata, falas de batalha e mensagens de itens).
- **Pontuação e acentuação:** removidos sinais `¡` remanescentes, corrigido caractere inválido em *Indico*, garantida a acentuação correta na tabela da fonte (`â`, `ô`, `õ`, `º`) e atualizada a ortografia (*Seiya*, *ideia*, *voo*, *Fênix*, *guardiões*, *demônio*, *Bem-vindos*, entre outros).
- **Naturalidade e fidelidade ao japonês:** corrigidos falsos cognatos, tratamento (*você*), tempos verbais, falantes (*Shura*, *Shiryu*), desvios de enredo da v1.3a (*carta Shunrei* no Yomotsu em vez de *Tonfa*, remoção de dica falsa em Gêmeos, *BigBang*, *Ainda é meu amigo*, falas da Vila Tecno de *Wad* e *Chefe Ogata*, preservação do diálogo original de *Ooishi*, *Estarei olhando por vocês*) e concordância (*Agil.*/*Agilidade*, *tá corado!*, *de dano*, *minha Excalibur*, etc.).
- **Terminologia oficial (CavZodiaco / Série Clássica BR):** padronização de nomes de personagens, golpes e cartas (*Aiolia*, *Aiolos*, *Milo*, *Mu*, *Camus*, *Bian*, *Io*, *Sorento*, *Isaak*, *Dócrates*, *Shô*, *Cássios*, *Minu*, *Jisty*, *Sírius*, *Thetis*, *Jaki*, *Moses*, *Algethi*, *Capella*, *Algol*, *Krishna*, *Tremy*, *Guerra Galáctica*, *Jamiel*, *Tóquio*, *Meteoro de Pégaso*, *Cólera do Dragão*, *Triâng.Dourado*, *Poder Héracles*, *Corrente Nebulosa*, *Trovão Aurora*, *Relâmpago de Plasma*, *Tesouro do Céu*, *Onda Relâmpago*, etc.) com reponteiramento seguro das tabelas afetadas.
- **Tela título:** logo corrigido de **`SAINT SEYA`** para **`SAINT SEiYA`** (seguindo o estilo da fonte de `SAiNT` e `PARADiSE`) e indicação atualizada para **`PATCH 1.4`**, mantendo os créditos originais da *Evil Darkness / L_Victor*.

Veja a lista completa de mudanças em [CHANGELOG.md](CHANGELOG.md).

## ROM base necessária

Aplique o patch **diretamente sobre a ROM japonesa limpa** (não aplique por cima da `v1.3a`):

| Campo | Valor |
| :--- | :--- |
| **Jogo (No-Intro)** | `Saint Paradise - Saikyou no Senshi-tachi (Japan).gb` |
| **Tamanho** | `262.144` bytes |
| **CRC32** | `D6FE3C56` |
| **SHA-1** | `E7CF9EABEAD0E5C0D3228871BB8219643E5BD7E0` |

## Como aplicar o patch

1. Baixe o arquivo `SD Saint Seiya Paradise (PT-BR v1.4).ips` na pasta [`patch/`](patch/) ou na aba **Releases**.
2. Use um aplicador de IPS como **Floating IPS (Flips)**, **Lunar IPS** ou o aplicador web **RomPatcher.js**.
3. Selecione a ROM japonesa limpa acima e o arquivo `.ips` para gerar a ROM traduzida.

## Guias e Documentação

- **[Manual do Jogador](MANUAL.md):** Controles, menus, atributos dos personagens, evolução das armaduras, técnicas, cartas, lojas, glossário e bastidores *(sem spoilers)*.
- **[Detonado](DETONADO.md)** *(com spoilers)*: Passo a passo dos Capítulos 1 a 3, uso das cartas-chave obrigatórias e segredo da Vila Tecno.
- **[Bestiário dos Chefes](BESTIARIO.md)** *(com spoilers)*: Nível, HP, CP, Ataque, Defesa, Agilidade e EXP de todos os chefes e subchefes.

## Créditos

- **Tradução original (v1.3a):** L_Victor (*Evil Darkness*)
- **Revisão, correções e v1.4:** chocoelho
