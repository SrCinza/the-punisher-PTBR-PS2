# O Justiceiro — Tradução PT-BR para PlayStation 2

Patch **1.0.1** de **The Punisher** para a edição americana de PlayStation 2 (**USA, SLUS-20864**). A tradução inclui menus, objetivos, tutoriais, avisos do HUD, diálogos legendados e elementos gráficos. O jogo mantém as vozes originais em inglês.

## Compatibilidade testada

| Plataforma | Versão | Escopo do teste |
| --- | --- | --- |
| **PCSX2** | **v2.9.192** | Campanha jogada do começo ao fim |
| **PlayStation 2 com Open PS2 Loader (OPL)** | **v1.2.0-Beta-2216-bb415d (MMCE)** | Tradução testada em console |

## Como aplicar o patch

O pacote de distribuição contém o patch `.xdelta` e um guia de aplicação. Use uma ISO original e sem alterações da edição USA. Confira o SHA-256 abaixo para identificar a base correta.

1. Extraia `The Punisher - PS2 PT-BR 1.0.1.xdelta` do ZIP da versão 1.0.1.
2. Em um aplicador compatível com xdelta3, selecione a ISO original como origem e o arquivo `.xdelta` como patch. Escolha um novo nome para a ISO de saída.
3. Abra a ISO gerada no PCSX2 ou carregue-a pelo OPL. Ative as legendas nas opções do jogo para exibir os diálogos das cenas em tempo real.

Também é possível aplicar o patch pela linha de comando com o [xdelta3](https://github.com/jmacd/xdelta-gpl/releases/tag/v3.1.0).

```text
xdelta3 -d -s "Punisher, The (USA).iso" "The Punisher - PS2 PT-BR 1.0.1.xdelta" "The Punisher - PS2 PT-BR 1.0.1.iso"
```

| Arquivo | SHA-256 |
| --- | --- |
| ISO original USA | `9665360b4f8448453b09158231a16a2607daca233e3f4d1f88bd7b13ed1d7bdb` |
| ISO traduzida 1.0.1 | `bc93ff233758c76c84bf1951a26b5a4277fedddfeff1a37e6d34aa3ed9f16c1c` |

As duas ISOs têm **1.990.492.160 bytes**. A aplicação do patch extraído do ZIP foi verificada por comparação byte a byte com a ISO usada para gerar a versão 1.0.1.

## Como a tradução foi feita

1. **Extração e inventário.** Scripts em Python leram a ISO e os pacotes VPP, extraíram as tabelas de texto TBL e decodificaram texturas PEG/VBM. O catálogo do Revisor reuniu **4.038 textos** e **8.576 grupos de texturas**. O OCR do Windows ajudou a localizar texto nas imagens, seguido de triagem visual.
2. **Tradução e revisão editorial.** O **ChatGPT Codex com o modelo GPT 6.2 Sol** preparou as propostas de tradução e auxiliou na criação das ferramentas. A tradução de PC da **Tribo Gamer** serviu de referência para textos com correspondência, incluindo falas de interrogatório, e forneceu os SRTs usados nos cinco vídeos `blur`. A revisão em jogo apontou textos que precisavam ser incluídos ou ajustados, como objetivos de missão, avisos de coleta e rótulos de interação.
3. **Imagens e fontes.** O **ImageGen do Codex** foi usado para adaptar recortes de telas, placas e do letreiro **O Justiceiro**. A reinserção com scripts em Python e Pillow preservou as dimensões e as paletas das texturas indexadas. Os atlas e as métricas das fontes receberam ajustes nos glifos e no espaçamento dos caracteres acentuados, inclusive na fonte condensada das dicas de carregamento e dos avisos do HUD.
4. **Revisor para Windows.** O aplicativo interno, feito com **Python, Tkinter e SQLite**, exibe lado a lado os originais do PS2, as propostas da IA e as referências de PC disponíveis. Permite editar textos, exportar e importar PNGs, aprovar alterações e gerar ISOs de teste. O painel de estatísticas registra a origem das aprovações e credita a edição manual a **Cinza**.
5. **Integração no jogo.** As ferramentas validaram a codificação Windows-1252, os marcadores e os limites de tamanho das falas. As referências aos fonemas foram atualizadas para manter os movimentos da boca com as legendas traduzidas. A verificação da estrutura dos pacotes e do disco ajudou a corrigir travamentos em transições como o velório e a biblioteca da Mansão Gnucci.
6. **Vídeos e versão 1.0.1.** Os vídeos foram exportados para triagem com **FFmpeg**. Os SRTs de `blur01` a `blur05` passaram por revisão de ortografia, pontuação e sentido com apoio de uma transcrição local das falas em inglês. A revisão ajustou 35 dos 50 trechos e preservou todos os tempos. O FFmpeg gravou as legendas nos quadros e o **RAD Video Tools** recompilou os vídeos em Bink 1. A reinserção preservou os pacotes de áudio originais, a taxa e a contagem de quadros. A versão 1.0.1 incorporou as cinco legendas revisadas.
7. **Distribuição.** O **xdelta3** gerou o patch a partir da ISO original USA e da ISO final revisada. O pacote permite reconstruir a tradução usando a própria cópia do jogo.

## Escopo da versão 1.0.1

Os cinco vídeos `blur` têm legendas embutidas. O vídeo de introdução e os demais vídeos mantêm o conteúdo original. Seis imagens e três miniaturas vinculadas ficaram reservadas para edição manual e podem aparecer em inglês.

## Créditos

- **Cinza** — revisão e edições manuais do projeto.
- **ChatGPT Codex · GPT 6.2 Sol** — propostas de tradução e apoio técnico. **ImageGen** — edição de elementos gráficos.
- **Tribo Gamer** — tradução de PC usada como referência e fonte dos SRTs dos cinco vídeos `blur`.
