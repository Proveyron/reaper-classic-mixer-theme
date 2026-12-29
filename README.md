Criado por [@lucas.silva.audio](https://www.instagram.com/lucas.silva.audio/)

# Mixer compacto 7.0 padrão - tema REAPER

Um tema REAPER 7 construído no layout padrão **7.0**com tiras de mixagem compactas no estilo Classic-1.x, para que dezenas de faixas caibam em uma tela em duas ou mais linhas. Desde a versão 1.3, ele usa os visuais do**LiveRig**: painéis de carvão escuro, botões planos do LiveRig, faders e knobs e medidores azuis - com todos os controles exatamente no tamanho e posição do Default 7.0.

## Download

**[⬇ Download Default_7.0_Compact_Mixer_v1.4.ReaperThemeZip](https://github.com/Proveyron/reaper-classic-mixer-theme/releases/download/v1.4/Default_7.0_Compact_Mixer_v1.4.ReaperThemeZip)** (v1.4)

Versões mais recentes e mais antigas estão em [Releases page](https://github.com/Proveyron/reaper-classic-mixer-theme/releases/latest). O nome do arquivo contém a versão, então cada versão aparece na lista de temas do REAPER como **Default_7.0_Compact_Mixer_v<version>**.

## Instalar

1. Baixe `Default_7.0_Compact_Mixer_v1.4.ReaperThemeZip`.
2. No REAPER: **Opções → Temas → Carregar tema…** e escolha o arquivo
(ou arraste-o para a janela do REAPER).
3. Abra o mixer ( `Ctrl+M` ). Com **Mostrar várias linhas de faixas quando o tamanho
permite** ativado no menu do mixer, as faixas são agrupadas em linhas.

## Layouts de mixagem

O mixer obtém três layouts (cada um também em 150% e 200%): clique com o botão direito em uma faixa do mixer → **Layout**. O track panel, transporte, envelopes e master mantêm o layout padrão 7.0.

| Estrutura | Tira | Conteúdo (superior → inferior) |
|---|---|---|
| **Compacto clássico** (padrão) | 54px | número do canal, nome da faixa, medidor de 51 px com leitura de pico e escala de dB, solo + mute, braço de gravação |
| **Fader compacto clássico** | 64px | mesmo, com um fader de volume de 24 px à esquerda de um medidor mais estreito |
| **Clássico ultracompacto** | 29px | número do canal, nome da faixa, medidor de 26 px, mudo, braço de gravação (sem solo) |

### Telas de alto DPI

Em um Retina Mac, um monitor 4K ou qualquer tela com escala acima de 125%, o REAPER usa automaticamente a versão correspondente de 150%/200% do layout selecionado. Os três layouts Clássicos estão incluídos nesse mapeamento desde a versão 1.4, portanto, eles mantêm o mesmo tamanho físico dos painéis padrão, em vez de serem renderizados na metade do tamanho.

Se nenhum layout de mixer for explicitamente selecionado, o REAPER muda o padrão para o layout padrão de 200% em alto DPI - escolha **Classic compact** (ou outro layout Classic) uma vez e seguirá a escala de exibição.

### Capturas de tela

REAPER maximizado em uma tela de 1920 × 1080, todas as faixas re-armadas, mixer acoplado.

**Classic compact** (padrão) — 32 faixas em 1 linha

![Classic compact, 32 tracks in 1 row](screenshots/classic-compact-1row.png)

**Compacto clássico** — 64 faixas em 2 linhas

![Classic compact, 64 tracks in 2 rows](screenshots/classic-compact-2rows.png)

**Fader compacto clássico** — 32 faixas em 1 linha (28 faixas cabem em 1920 px; o restante rola)

![Classic compact fader, 32 tracks in 1 row](screenshots/classic-compact-fader-1row.png)

**Fader compacto clássico** — 64 faixas em 2 linhas

![Classic compact fader, 64 tracks in 2 rows](screenshots/classic-compact-fader-2rows.png)

**Clássico ultracompacto** — 64 faixas em 1 linha (master oculto do mixer)

![Classic ultra compact, 64 tracks in 1 row](screenshots/classic-ultra-compact-1row.png)

**Clássico ultracompacto** — 128 faixas em 2 linhas (master oculto do mixer)

![Classic ultra compact, 128 tracks in 2 rows](screenshots/classic-ultra-compact-2rows.png)

Detalhes:

- **Visuais LiveRig, mesma geometria.** Botões (laranja mudo, amarelo solo, braço de gravação vermelho,
monitor / FX / fase azul, bypass âmbar, modos de automação em suas próprias cores), tampas de fader com uma linha azul, ranhuras simples, botões de arco e botões quadrados de transporte são redesenhados dentro da área de cada imagem original. Cada imagem mantém seu tamanho de pixel, contagem de quadros e marcadores de estiramento, e `rtconfig.txt` altera apenas os valores de cor, portanto, nada se move ou é redimensionado.
- **Tema escuro.** Painel de trilha e fundo do mixer `#2C2F34`, campo escuro para nome da trilha;
as faixas selecionadas recebem um campo de nome **âmbar** e a sobreposição de seleção é mais clara (10%).
- **Azul em vez de verde** para medidores, atividades e rótulos: os medidores VU funcionam em azul → luz
azul → âmbar → vermelho e as trilhas re-armadas mostram medidores azuis, números de escala, leitura de pico e nomes de trilhas. Os clipes ainda deixam o medidor e a leitura de pico vermelhos.
- As leituras de volume são âmbar.

## Construído a partir de

- Tema Cockos **Default 7.0** fornecido com o REAPER 7.83 ( `Default_7.0.ReaperThemeZip` ).
- Layout changes are in [`source/rtconfig.txt`](source/rtconfig.txt): macro `drawMcpClassic`
mais seus blocos `Layout` e o layout padrão do mixer (sem nome) aponta para ele.
- visuais v1.3: controle imagens redesenhadas no estilo LiveRig em seus tamanhos originais, todos os outros
imagens recoloridas para a paleta LiveRig, valores de cores em `rtconfig.txt ` e as cores `.ReaperTheme` atualizadas.

## Registro de alterações

- **v1.4** - escala HiDPI corrigida para os layouts Clássicos: *Classic compact*,
*Classic compact fader * e *Classic ultra compact* estavam faltando no mapa de tradução de DPI, então em um Retina Mac ou outro monitor de alto DPI eles permaneceram em 100% e pareciam com metade do tamanho. Eles agora mudam para a versão 150%/200%, como os layouts de estoque.
- **v1.3** - Visuais do LiveRig: painéis de carvão escuro, botões LiveRig, faders, knobs e
transporte (mesmos tamanhos e posições de antes), nomes de trilhas selecionadas em âmbar, azul em vez de verde para medidores, trilhas e atividades re-armadas, linhas de fader azuis.
- **v1.2** — renomeado para *Default 7.0 Compact Mixer* (arquivo de tema
`Default_7.0_Compact_Mixer_v1.2`); os nomes das trilhas armadas novamente são verdes em vez de vermelhos no painel da trilha e nos layouts do mixer de estoque.
- **v1.1** — medidores verdes armados novamente em todos os layouts, incluindo o mixer 7.0 padrão
layouts e painel de pista (medidores verticais e horizontais).
- **v1.0** — primeiro lançamento (como `Default_7.0_ClassicMixer` ).

## Licença

O tema Padrão 7.0 é © Cockos Inc e licenciado sob [GNU LGPL v2 or later](https://www.gnu.org/licenses/lgpl.html). Esta versão modificada é distribuída sob a mesma licença — veja [LICENSE](LICENSE).
