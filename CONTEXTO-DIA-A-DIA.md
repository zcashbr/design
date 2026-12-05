# Contexto para o dia a dia do design

Tirado dos 19 relatórios mensais de design (maio/2025 a novembro/2026, issues "Design" em github.com/james-katz/zcash-brazil), com cada post conferido no X em 02/12/2026. Catálogo peça a peça: [relatorios/CATALOGO.csv](relatorios/CATALOGO.csv).

## O que o time entrega

- **666 peças em 19 meses**, cerca de 35 por mês e 1.463 imagens no total. No repositório ficaram 639: saíram 27 sem post confirmado (rascunho, teste, template interno, link morto).
- Mistura por tipo:
  - posts editoriais sobre notícia e marco da rede (Maya, Tachyon, Near Intents, Hyperliquid, Phantom…): cerca de 44%
  - Shielded Magazine / Shielded News, de 5 a 9 imagens por edição: cerca de 23%
  - banners de série e de live (Zebra Talk, ZEC Insider, Office Hours, Arborist, ZECTrivia): cerca de 10%
  - eventos e estande (parede 2,0 x 2,5 m, balcão, cubos, flyer): cerca de 6%
  - vídeo (motion, tutoriais, shorts, recaps): cerca de 9%
  - merch (adesivos, camisetas, óculos, ledger, loja): cerca de 4%
  - Zepe e músicas: o resto
- **Onde sai:** dos posts que ainda estão no ar, 418 são da @zcashbrazil, 38 da @LiveZEC, 15 do X da Mine (@taminevg) e 10 do seu (@pedamerico). O resto são parceiros (Modular Crypto, Nym Português, OffChain Brazil, Shielded Labs, ZK AV Club).

## O que isso pede no dia a dia

1. **Toda peça tem que nascer com o link do post.** O relatório do mês é montado com título, imagens e link, e foi esse link que permitiu bater as peças com o X: **534 peças confirmadas no ar**, 78 publicadas em outra rede (YouTube, Substack, Instagram), 51 sem link nenhum (impressão e evento, na maioria) e só 3 com post que não abre mais. Peça sem link vira peça que não dá para provar na proposta.
2. **3 peças têm post que não abre mais no X** (1 apagado, 2 restritos). Quando um post for apagado, trocar o link no relatório pelo novo ou anotar o motivo. Elas estão no CATALOGO.csv com status "X apagado/fora".
3. **O que não vai para o X precisa de outra prova:** newsletter (Substack/Free2Z), shorts (YouTube) e peças de impressão (estande, cubos, adesivos). Para impressão, guardar foto do evento e o PDF de gráfica no repositório.
4. **Fechar o mês pelo repositório:** jogar os finais em `relatorios/AAAA-MM/<peça>/` no dia da publicação e acrescentar a linha no CATALOGO.csv. O relatório do fim do mês sai dessa pasta, sem garimpar o Discord, onde só o #staff-design já tem 4.898 mensagens com arquivo.
5. **Séries fixas do mês, planejadas antes:** Shielded Magazine (semanal), Zona Z (semanal), ZEC Insider, Zebra Talk, Office Hours e Arborist Call. Elas respondem por um terço do volume e podem sair de moldes (`ZEC Insider`, `Zebra Talk` e `Shielded Magazine` já têm skill na pasta da Zcash Brasil).
6. **Marca separada:** LiveZEC fica na pasta e na tag dele, mesmo quando sai no relatório da Zcash Brasil.

## Como o repositório está organizado

```
relatorios/AAAA-MM/<peça>/01.png ...   finais publicados, um diretório por peça do relatório
relatorios/CATALOGO.csv                mês, peça, nº de imagens, status no X, link do post, link do relatório
merch/ eventos/ banners/ ...           arquivos-fonte e de gráfica (do inventário local e do git da Mine)
CUSTOS.md                              ferramentas e produção física
```
