# Changelog

## v1.4 (2026-11-27)

Revisão completa sobre a tradução `v1.3a` (*Evil Darkness / L_Victor*), gerada como patch `.ips` único (`30.002` bytes, SHA-1 `59747a6fe5bb7ccb92b96c455d263b1636cd0478`) aplicável diretamente sobre a ROM japonesa limpa (`SHA-1: E7CF9EABEAD0E5C0D3228871BB8219643E5BD7E0`), resultando na ROM final com `SHA-1: 13746F6EBCEAFAA087E645F52E8055FC731DE2ED`.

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
- Recálculo dos checksums de cabeçalho (`0xE8`) e global (`0x62F5`) da ROM.

### Correções de texto, gramática e terminologia
- Traduzidos blocos remanescentes em espanhol (diálogo de Kanon/Dragão Marinho, Escudo do Santuário, Chefe Ogata, falas de combate e descrições como *R.Sangue*, *Feito!*, *Vazio*, *Ficou bom?*, *Ha ha ha!*, *Agora*).
- Removidos sinais de exclamação invertidos (`¡` / `0x31`) e caracteres espúrios; verificados e corrigidos os glifos de acentuação na fonte da ROM (`â` / `0x73` em *Atlântico*, *ânfora*, *Câncer*, *C.Relâmpago*, *Onda Relâmpago*, *Triâng.Dourado*; `ô` / `0xF7` em *demônio*, *Shô*; `õ` / `0x32` em *guardiões*; `í` / `0x2C` em *Sírius*; `é` / `0x2B` em *Poder Héracles*; `º` / `0x31` em *7ºSent.* e *2º*), além da substituição do glifo inválido em `<76>ndico` por `Indico`.
- Padronizados pronomes de tratamento (`tu`/`és`/`tens`/`queres`/`podes` → `você`/`é`/`tem`/`quiser`/`pode`) e corrigidos falantes, concordância, regência, tempos verbais e typos (*1 de dano*, *Gostaram do mapa*, *Deixei*, *É verdade*, *Para encontrá-lo*, *Protejam-na*, *Obrigada!*, *Entretanto, é muito tarde*, *A Armadura se reuniu*, *Nunca fui derrotado*, *Algo acontece a Poseidon*, *Por que o Patriarca*, *Há 13 anos, quando*, *Em breve saberão*, *Talvez estivéssemos equivocados*, *Espere!*, *Venha cobrir meu corpo, armadura!*, *Eu lutarei. Sigam vocês.*, *Nós o venceremos de todo jeito.*, *Usou-os pra*, *do outro dia*, *Vá, Shun.*, *Tenho medo[...]*, correção de falante `Gêmeos` → `Shura` em Capricórnio com *meu Ataque Mortal*, etc.).
- Corrigido o terceiro atributo do RPG de `Cond.` / `Condição` para `Agil.` / `Agilidade=` (correspondente a *すばやさ* / Agilidade no original japonês, evitando confusão com *Vel. Texto*), e ajustadas as mensagens de combate `se cora!` para `tá corado!`.
- Atualizada a ortografia vigente (*ideia*, *voo*, *Para Poseidon*, *Fênix*, *atrás*, *jovens*, *Bem-vindos*, *Quê?*, *Srta.*).
- Padronizados nomes de personagens, locais, golpes e cartas segundo a localização brasileira oficial (*CavZodiaco* / anime e mangá clássicos): *Aiolia*, *Aiolos*, *Milo*, *Mu*, *Camus*, *Aldebaran*, *Bian*, *Io* (*Io de Cila*), *Sorento*, *Isaak*, *Krishna*, *Kasa* (*Lymnades*), *Thetis*, *Dócrates*, *Shô*, *Cássios*, *Minu*, *Jisty*, *Sírius*, *Jaki*, *Moses*, *Asterion*, *Algethi*, *Capella*, *Algol*, *Tremy*, *Julian*, *Odin*, *Guerra Galáctica*, *Jamiel*, *Tóquio*, *Meteoro de Pégaso*, *Cólera do Dragão*, *Corrente Nebulosa*, *Trovão Aurora*, *Relâmpago de Plasma*, *Tesouro do Céu*, *Onda Relâmpago*, *Golpe dos Mil Braços*, *Rendição Divina*, *Turbilhão de Pégaso*, *Dragão Voador*, *Triâng.Dourado*, *Poder Héracles*, *Sismo* → *Tremor* / *Terremoto*, *Tonfa*, *Corrente*, *Nunchaku*.
