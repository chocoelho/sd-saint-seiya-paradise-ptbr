# Changelog

## v1.4 (2026-11-27)

Revisão completa sobre a tradução `v1.3a` (*Evil Darkness / L_Victor*), gerada como patch `.ips` único (`30.006` bytes, SHA-1 `e58909417f41f8d8a58c9539e08ceaa169f62208`) aplicável diretamente sobre a ROM japonesa limpa (`SHA-1: E7CF9EABEAD0E5C0D3228871BB8219643E5BD7E0`), resultando na ROM final com `SHA-1: CBDAA2EF2ECD108CC89FE6DEE558A2BCCB9FF821`.

### Correções técnicas e gráficas
- Revertidos bytes espúrios fora de blocos de texto nos endereços `0x1C882` (Banco `07`) e `0x298A5` (Banco `0A`).
- Restaurados os tile IDs de sprite em `0x0852D` (`5E 5F 60 61`), corrigindo NPCs da vila de testes que apareciam como blocos/portas `16x16`.
- Realinhados ponteiros quebrados no meio de palavras:
  - Banco `00` (`0x02100` → `0x03AC7` `'você?'`; `0x0212A` → `0x0279A` `'Hyoga'`).
  - Banco `06` combate (`0x1AEAF` → `0x1B012` `'Temos parte'`, evitando o corte do `'T'` inicial) e `0x1ADD` (`'Nunch.'`).
- Reponteiramento limpo (mantendo o tamanho total exato dos blocos) de tabelas de golpes (`0x120D–0x12B6`), dicionário/personagens (`0x1522–0x169C`), nomes de cartas (`0x1A83–0x1A9E`), descrições de cartas (`0x1B2CD–0x1B2DB`) e diálogo da Vila Tecno (`0x18DE6–0x18DEC` para `Chefe Ogata:`).
- Eliminados espaços iniciais espúrios remanescentes de `¡` (`0x024EF`, `0x19EDE`, `0x1B012`), espaços antes de pontuação herdados de entradas do dicionário (`Bian`, `Cav. Marinho`, `Dio`, `Moses`, `Minu`, `vocês`, `guardiões`), e espaços duplos internos (`0x1AFE8` `Defesa +`, `0x02885`, entre outros).
- Edição dos tiles 2bpp da tela título (`0x34405–0x34454` e `0x34505–0x34554`) para corrigir **`SAINT SEYA`** para **`SAINT SEiYA`** mantendo a fonte original.
- Atualização do texto da tela título de `PATCH 1.3a` para `PATCH 1.4` e `SAINT SEYA BR` para `SAINT SEIYA BR`.
- Recálculo dos checksums de cabeçalho (`0xE8`) e global (`0x63FA`) da ROM.

### Correções de texto, gramática, fidelidade ao japonês e terminologia
- Traduzidos blocos remanescentes em espanhol (diálogo de Kanon/Dragão Marinho, Escudo do Santuário, Chefe Ogata, falas de combate e descrições como *R.Sangue*, *Feito!*, *Vazio*, *Ficou bom?*, *Ha ha ha!*, *Agora*).
- Removidos sinais de exclamação invertidos (`¡` / `0x31`) e caracteres espúrios; verificados e corrigidos os glifos de acentuação na fonte da ROM (`â` / `0x73` em *Atlântico*, *ânfora*, *Câncer*, *C.Relâmpago*, *Onda Relâmpago*, *Triâng.Dourado*; `ô` / `0xF7` em *demônio*, *Shô*; `õ` / `0x32` em *guardiões*; `í` / `0x2C` em *Sírius*; `é` / `0x2B` em *Poder Héracles*; `º` / `0x31` em *7ºSent.* e *2º*), além da substituição do glifo inválido em `<76>ndico` por `Indico`.
- Corrigidos desvios de sentido da `v1.3a` frente ao original japonês: dica da Colina do Yomotsu corrigida para a carta **`Shunrei`** (`0x1A604`, antes *Tonfa*), carta **`BigBang`** (`0x01C32`, antes *Relógio*), troca de **`Shun` → `Shiryu`** na Casa de Aquário (`0x1AD52`), remoção da dica falsa da carta *Touro* em Gêmeos (`0x1A561`), **`minha Excalibur`** em Capricórnio (`0x1A8BC`, concordância com o token real `E1:10`), **`Estarei olhando por vocês.`** no diálogo do Mu (`0x19FC0`), **`Repouse com calma.`** no Chefe Ogata (`0x1955A`), e **`Ainda é meu amigo.`** / **`Mas antes[...]`** em Hyoga × Isaak (`0x027AA`).
- Padronizados pronomes de tratamento (`tu`/`és`/`tens`/`queres`/`podes` → `você`/`é`/`tem`/`quiser`/`pode`) e corrigidos falantes, concordância, regência, tempos verbais e typos (*1 de dano*, *Gostaram do mapa*, *Deixei*, *É verdade*, *Para encontrá-lo*, *Protejam-na*, *Obrigada!*, *Entretanto, é muito tarde*, *A Armadura se reuniu*, *Nunca fui derrotado*, *Algo acontece a Poseidon*, *Por que o Patriarca*, *Há 13 anos, quando*, *Em breve saberão*, *Talvez estivéssemos equivocados*, *Espere!*, *Venha cobrir meu corpo, armadura!*, *Eu lutarei. Sigam vocês.*, *Nós o venceremos de todo jeito.*, *Usou-os pra*, *do outro dia*, *Tenho medo[...]*).
- Corrigido o terceiro atributo do RPG de `Cond.` / `Condição` para `Agil.` / `Agilidade=` (correspondente a *すばやさ* / Agilidade no original japonês, evitando confusão com *Vel. Texto*), ajustada a falha de fuga `Não seguirão.` → `Sem saída!` (*おいつかれた*), e ajustadas as mensagens de combate `se cora!` → `tá corado!`.
- Atualizada a ortografia vigente (*ideia*, *voo*, *Para Poseidon*, *Fênix*, *atrás*, *jovens*, *Bem-vindos*, *Quê?*, *Srta.*).
- Padronizados nomes de personagens, locais, golpes e cartas segundo a localização brasileira oficial (*CavZodiaco* / anime e mangá clássicos): *Aiolia*, *Aiolos*, *Milo*, *Mu*, *Camus*, *Aldebaran*, *Bian*, *Io* (*Io de Cila*), *Sorento*, *Isaak*, *Krishna*, *Kasa* (*Lymnades*), *Thetis*, *Dócrates*, *Shô*, *Cássios*, *Minu*, *Jisty*, *Sírius*, *Jaki*, *Moses*, *Asterion*, *Algethi*, *Capella*, *Algol*, *Tremy*, *Julian*, *Odin*, *Guerra Galáctica*, *Jamiel*, *Tóquio*, *Meteoro de Pégaso*, *Cólera do Dragão*, *Corrente Nebulosa*, *Trovão Aurora*, *Relâmpago de Plasma*, *Tesouro do Céu*, *Onda Relâmpago*, *Golpe dos Mil Braços*, *Rendição Divina*, *Turbilhão de Pégaso*, *Dragão Voador*, *Triâng.Dourado*, *Poder Héracles*, *BigBang*, *Sismo* → *Tremor* / *Terremoto*, *Tonfa*, *Corrente*, *Nunchaku*.
