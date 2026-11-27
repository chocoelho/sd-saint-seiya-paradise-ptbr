# Changelog

## v1.4 (2026-11-26)

Revisão completa sobre a tradução `v1.3a` (*Evil Darkness / L_Victor*), gerada como patch `.ips` único aplicável diretamente sobre a ROM japonesa limpa.

### Correções técnicas e gráficas
- Revertidos bytes espúrios fora de blocos de texto nos endereços `0x1C882` (Banco `07`) e `0x298A5` (Banco `0A`).
- Restaurados os tile IDs de sprite em `0x0852D` (`5E 5F 60 61`), corrigindo NPCs da vila de testes que apareciam como blocos/portas `16x16`.
- Reponteiramento limpo (sem alteração de tamanho líquido dos blocos) das tabelas de personagens (`0x1522–0x160C`), nomes de cartas (`0x1A83–0x1A89`), descrições de cartas (`0x1B2CD–0x1B2DB`) e diálogo da Vila Tecno (`0x18DE6–0x18DEC`) para padronizar `Chefe Ogata:` com dois-pontos, além da correção do ponteiro `0x1ADD` (`Nunch.`).
- Edição dos tiles 2bpp da tela título (`0x34405–0x34454` e `0x34505–0x34554`) para corrigir **`SAINT SEYA`** para **`SAINT SEiYA`** mantendo a fonte original.
- Atualização do texto da tela título de `PATCH 1.3a` para `PATCH 1.4` e `SAINT SEYA BR` para `SAINT SEIYA BR`.
- Recálculo dos checksums de cabeçalho (`0xE8`) e global (`0x618D`) da ROM.

### Correções de texto, gramática e terminologia
- Traduzidos blocos remanescentes em espanhol (diálogo de Kanon/Dragão Marinho, Escudo do Santuário, Chefe Ogata, falas de combate e descrições como *R.Sangue*, *Feito!*, *Vazio*, *Ficou bom?*, *Ha ha ha!*, *Agora*).
- Removidos sinais de exclamação invertidos (`¡` / `0x31`) e corrigido o caractere `â` (`0x73`) em palavras como *Atlântico*, *ânfora*, *Câncer*, *C.Relâmpago* e *Onda Relâmpago*, além de *õ* (`0x32`) e *ô* (`0xF7` em *demônio*).
- Restaurado `7ºSent.` com `º` (`0x31`) e substituído o tile inválido em `<76>ndico` por `Indico`.
- Corrigidos falsos cognatos, tempos verbais, concordância e typos adicionais (*1 de dano*, *Gostaram do mapa*, *Deixei*, *É verdade*, *Para encontrá-lo*, *Protejam-na*, *Julian*, *Bem-vindos*, *Onde está?*, *Entretanto, é muito tarde*, *A Armadura se reuniu*, *Nunca fui derrotado*, *em Saori Kido*, *Você é o Cavaleiro de Aries*, *Usarei*, *Dormirá*, *Se arrependerá*, *cobrirá*, *Desta vez*, *no seu sonho*, *É um dos*, *É Saga*, *Vem, armadura cobrir meu corpo!*).
- Corrigidos bugs revelados na expansão de tokens do script (*Nada poderá me deter.*, *Não vão chegar a Poseidon.*, *Sempre lutarei*, *Eu lutarei.*, *Acabarei com vocês!*, *sua morte!*, *As 12 Casas*, *Irmãozinho!*, *Não era assim.*, *Você é Mu*, *nada a ver*, *em troca do*, *Obrigada!*, *Curem-no*).
- Atualizada a ortografia e acentuação (*Seiya*, *jóvens* → *jovens*, *átras* → *atrás*, *Fênix*, *guardiães*, *Parabéns*, *demônio*, *salvo*, *Bem-vindos!*, *sorri!*, *ideia*, *Para Poseidon*, *Voo Mortal*).
- Corrigido o terceiro atributo do RPG de `Cond.` / `Condição` para `Agil.` / `Agilidade` (correspondente a *すばやさ* / Agilidade no original japonês, evitando confusão com *Vel. Texto*), e ajustadas as mensagens de combate `se cora!` para `tá corado!`.
- Padronizados nomes de personagens, golpes e cartas (*Aiolia*, *Milo*, *Mu*, *Camus*, *Bian*, *Moses*, *Docrates*, *Odin*, *Algethi*, *Capella*, *Tétis*, *Algol*, *Krishna*, *Meteoro de Pégaso*, *Cólera do Dragão*, *Corrente Nebulosa*, *Trovão Aurora*, *Relâmpago de Plasma*, *Tesouro do Céu*, *Onda Relâmpago*, *Golpe dos Mil Braços*, *Rendição Divina*, *Turbilhão de Pégaso*, *Dragão Voador*, *Sismo* → *Tremor* / *Terremoto*, *Tonfa*, *Corrente*, *Nunchaku*).
